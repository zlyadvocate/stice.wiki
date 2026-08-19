## 0. Background: What is RFC6062 TURN‑TCP Allocation

Standard TURN (RFC5766) allows TURN control messages to run over TCP/TLS, but **relayed payload traffic still flows over UDP**IETF. When enterprise firewalls completely block all UDP outbound, vanilla TURN cannot relay application data at all.

**RFC6062 defines TCP Allocations for TURN**: both client‑server control channel **and relayed peer‑to‑peer payload run fully over TCP**IETF Datat.... Two operation modes are specified:

- **Mode A (`CONNECT`)**: Client actively opens an outbound TCP connection toward remote peer via TURN server.
- **Mode B (`CONNECTION‑ATTEMPT` / `CONNECTION‑BIND`)**: TURN server accepts incoming TCP connections on behalf of client and forwards them to the client.

### libjuice / libdatachannel limitation

libjuice only implements RFC5766. Even with `?transport=tcp` on TURN URI, only control signalling uses TCP; relay data remains UDP. There is no RFC6062 TCP‑allocation client implementation in libjuice.

> 
> Important distinction
> | Feature | RFC6062 TURN‑TCP Allocation | RFC6544 ICE‑TCP |
> |---|---|---|
> | Traffic path | Relayed via TURN server | Direct P2P hole‑punching, no relay |
> | SDP candidate type | `relay proto=tcp` | `host` / `srflx proto=tcp` |
> | Server dependency | Requires RFC6062‑capable TURN server (`stserver`) | No server required |
> | Primary use‑case | UDP‑blocked networks where direct P2P fails | Direct native‑to‑native TCP hole‑punching |

> 
> Browsers **do not implement RFC6062**. This capability works **native‑to‑native applications only**. Browser peers will ignore TCP relay candidates and fall back to UDP.

## 1. Architecture Overview

```
Application code (libdatachannel public API unchanged)
        ↓
libdatachannel (PeerConnection, DataChannel, SDP / Signaling)
        ↓
stice `juice_compat.cpp` — libjuice‑compatible ABI shim
        ↓
stice core: full RFC6062 client implementation, Connect / Connection‑Attempt / Connection‑Bind state‑machine
        ↓
stserver: built‑in RFC6062‑aware STUN/TURN server
```

> 
> Application‑level source code requires zero modification. Only swap ICE backend during compile‑time.

## 2. Source & Build Integration

### 2.1 Clone repositories

```
git clone https://github.com/zlyadvocate/stice.git third_party/stice
git clone https://github.com/paullouisageneau/libdatachannel.git third_party/libdatachannel
```

### 2.2 CMakeLists.txt minimal configuration

```
cmake_minimum_required(VERSION 3.16)
project(stice_rfc6062_demo LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Build stice, enable built‑in stserver
option(STICE_BUILD_TESTS OFF)
option(STICE_BUILD_STSERVER ON)
add_subdirectory(third_party/stice)

# libdatachannel: replace bundled libjuice with stice
option(USE_NICE OFF)
option(BUILD_EXAMPLES OFF)
option(BUILD_TESTS OFF)
set(RTC_SYSTEM_JUICE ON CACHE BOOL "Use stice as libjuice‑compatible ICE backend")
add_subdirectory(third_party/libdatachannel)

add_executable(demo main.cpp)
target_link_libraries(demo PRIVATE datachannel-static LibJuice::LibJuiceStatic)
```

### 2.3 Compile

```
cmake -B build -S . -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(nproc)
```

## 3. Deploy stserver (stice built‑in RFC6062 TURN/STUN server)

> 
> Coturn has incomplete RFC6062 support. For testing, use `stserver` shipped inside stice.

1. Copy example configuration

```
cp third_party/stice/stserver.conf.example ./stserver.conf
```

Minimal `stserver.conf`:

```
udp_listen = "0.0.0.0:3478"
tcp_listen = "0.0.0.0:3478"
# Optional TLS: tls_listen = "0.0.0.0:5349"

users = "testuser:mypassword"
```

2. Launch stserver

```
./build/third_party/stice/stserver --config stserver.conf
```

## 4. libdatachannel application example

> 
> No special API changes. stice’s compat layer internally negotiates RFC6062 TCP allocation when TURN URI specifies `transport=tcp`.

```
#include <rtc/rtc.hpp>
#include <iostream>

int main()
{
    rtc::Configuration config;

    config.iceServers.emplace_back("stun:stun.l.google.com:19302");

    // TURN server with transport=tcp hint for RFC6062 TCP allocation
    config.iceServers.push_back({
        "turn:127.0.0.1:3478?transport=tcp",
        "testuser",
        "mypassword"
    });

    auto pc = std::make_shared<rtc::PeerConnection>(config);

    pc->onGatheringStateChange([](rtc::PeerConnection::GatheringState s) {
        std::cout << "GatheringState: " << static_cast<int>(s) << std::endl;
    });

    pc->onIceCandidate([](rtc::Candidate cand) {
        // Trickle‑ICE: forward candidate to remote peer via your signalling
        std::cout << "Candidate: " << cand.candidate() << "\n";
    });

    pc->onStateChange([](rtc::PeerConnection::State state) {
        std::cout << "PeerConnection state: " << rtc::to_string(state) << std::endl;
    });

    pc->onDataChannel([](std::shared_ptr<rtc::DataChannel> dc) {
        dc->onOpen([](){
            std::cout << "DataChannel open, may run over RFC6062 TCP‑relay\n";
        });
        dc->onMessage([](auto msg) {
            if(std::holds_alternative<std::string>(msg)) {
                std::cout << "recv: " << std::get<std::string>(msg) << std::endl;
            }
        });
    });

    // SDP offer / answer signalling workflow unchanged
    // auto offer = pc->createOffer();
    // pc->setLocalDescription(offer);

    return 0;
}
```

### Verify RFC6062 TCP relay is active

Look for relay candidate with `proto=tcp` in candidate log output:

```
Candidate: candidate:... typ relay proto tcp ...
```

When this relay candidate is selected by ICE checklist, **all peer payload traffic goes fully over TCP via TURN server**.

> 
> To force TCP‑only testing: block all UDP outbound on firewall, keep TCP 3478 open.

## 5. Unit‑test validation

stice includes tier‑1 unit tests for RFC6062 state‑machine (`CONNECT`, `ConnectionAttempt`, `ConnectionBind`):

```
ctest --test-dir build/third_party/stice -R test_turn --output-on-failure
```

End‑to‑end integration test against running `stserver`:

```
./build/third_party/stice/test_stserver_all 127.0.0.1 3478 turn-tcp
```

## 6. End‑to‑end test procedure

1. On both test hosts, configure firewall to drop all UDP outbound traffic; allow TCP outbound only.
2. Both binaries link stice as ICE backend.
3. `stserver` runs on public reachable machine with tcp/udp port 3478 open.
4. Exchange SDP and Trickle‑ICE candidates via signalling service.
5. Observe log output for `relay proto=tcp` candidate.
6. PeerConnection enters `connected` state, DataChannel can send/receive messages.
Successful result confirms full RFC6062 TCP‑relay path works.

> 
> Both communicating peers must use stice for full RFC6062 flow. Mixed browser‑native scenarios will fall back to UDP relay or fail.

## 7. Known limitations

1. **Web browsers do not support RFC6062 TCP allocations**. Only native‑to‑native works.
2. TCP relay brings retransmission and congestion‑control overhead; higher latency than UDP, suitable for non‑ultra‑low‑latency DataChannel workloads.
3. `stserver` is experimental; additional stress‑testing is required before public‑internet heavy‑load deployment.
4. Coturn’s RFC6062 implementation is incomplete; prefer `stserver` for RFC6062 testing.
5. The `juice_compat.cpp` ABI shim aims for compatibility with libjuice public API, subtle behavioural differences may exist in corner‑cases.

## 8. Frequently Asked Questions

### Q: Is `turn:xxx?transport=tcp` equal to RFC6062?

**No**. `transport=tcp` in vanilla libjuice only makes **TURN control connection run on TCP**. Relay payload traffic is still UDP. RFC6062 TCP allocation makes **relay payload also run over TCP**IETF.

### Q: Do I need modify libdatachannel source‑code for RFC6062?

No source‑code modification required. Replace ICE backend with stice at compile‑time. Business‑level PeerConnection / DataChannel API remains identical.

## 9. Summary

With stice and its libjuice‑compatible shim layer, libdatachannel gains complete **RFC6062 TURN‑TCP allocation capability**. This enables full‑TCP relayed communication for native applications in harsh network environments where all UDP traffic is blocked.

- Zero application‑level code changes; ICE backend swapped only during compilation.
- Distinct from RFC6544 ICE‑TCP (direct P2P TCP hole‑punching).
- Requires RFC6062‑capable TURN server (`stserver` included).
- Limited to native‑to‑native communication, browsers cannot participate in RFC6062 TCP relay.

> 
> Repository: [[https://github.com/zlyadvocate/stice](https://link.wtturl.cn/?target=https%3A%2F%2Fgithub.com%2Fzlyadvocate%2Fstice&scene=im&aid=582478&lang=zh)](https://link.wtturl.cn/?target=https%3A%2F%2Fgithub.com%2Fzlyadvocate%2Fstice&scene=im&aid=582478&lang=zh)
> License: Mozilla Public License 2.0