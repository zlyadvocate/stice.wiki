Welcome to the stice wiki!
<html>
<body>
<!--StartFragment--><blockquote><p><strong>stice is experimental software, NOT production‑ready</strong>, for prototyping and specialized network scenarios only.</p>
</blockquote><h2>0. What is ICE‑TCP / TCP‑STUN (RFC6544)</h2><p>libdatachannel defaults to <strong>libjuice</strong> as its ICE backend, which is UDP‑only. It cannot generate or process TCP ICE candidates.</p><p><strong>ICE‑TCP (RFC6544)</strong> brings full ICE workflow over TCP transportIETF Datat...:</p><ol style="list-style-type: decimal;">
<li>Gather TCP‑type host candidates (<code>tcptype active/passive/simultaneous‑open</code>)</li>
<li>Send STUN Binding requests over established TCP connections for <strong>TCP‑STUN connectivity checks</strong></li>
<li>Establish direct peer‑to‑peer TCP hole‑punching without any TURN relay server</li>
<li>UDP and TCP candidates can co‑exist; ICE agent selects the best available path automatically</li>
</ol><blockquote>
<p>Important distinction of two frequently‑confused specifications</p>
</blockquote>
















<p>表格</p>
Technology | Description
-- | --
ICE‑TCP RFC6544 (TCP‑STUN) | P2P direct TCP candidates, STUN connectivity‑check over TCP. No TURN server required, direct NAT hole‑punching.
RFC6062 TURN‑TCP allocation | Relayed TCP traffic via a TURN server, covered in another wiki article.

<blockquote>
<p>stice implements both specifications completely:</p>
<ul style="list-style-type: disc;">
<li>RFC6544 ICE‑TCP for direct TCP P2P hole‑punching</li>
<li>RFC6062 for TURN‑TCP relayed traffic
libdatachannel application code stays identical; you get both capabilities after swapping backend at compile‑time.</li>
</ul>
</blockquote><h2>9. Frequently Asked Questions</h2><h3>Q: Why cannot libjuice implement TCP‑STUN?</h3><p>libjuice is designed as a <strong>UDP‑only ICE implementation</strong>. It contains no code path for TCP candidates or TCP‑based connectivity checks, it simply discards TCP transport candidates.</p><h3>Q: Does <code>turn:xxx?transport=tcp</code> mean I am using ICE‑TCP RFC6544?</h3><p><strong>No</strong>. <code>?transport=tcp</code> only makes the control signalling between client and TURN server run over TCP. ICE connectivity checks and peer‑to‑peer candidates still use UDP datagrams. This is NOT RFC6544 direct TCP‑STUN hole‑punching.</p><h3>Q: Do I need to modify libdatachannel source code to enable ICE‑TCP?</h3><p>No changes required. The <code>juice_compat.cpp</code> shim automatically generates <code>active/passive/so</code> TCP host candidates and exports them to SDP. libdatachannel upper‑level API is fully transparent.</p><h2>10. Summary</h2><p>By leveraging stice’s libjuice‑compatible shim layer, you can equip libdatachannel with <strong>RFC6544 ICE‑TCP (TCP‑STUN)</strong> capability, achieving native‑to‑native direct TCP hole‑punching for harsh network environments where UDP is completely blocked.</p><ul style="list-style-type: disc;">
<li>Zero modifications for application‑level business code; replace ICE backend only during compilation.</li>
<li>Clear separation: direct P2P ICE‑TCP (RFC6544) vs relayed TURN‑TCP (RFC6062).</li>
<li>Only works for native application‑to‑native‑application communication; browsers do not support this IETF standard.</li>
</ul><blockquote>
<p>Repository: <a href="https://link.wtturl.cn/?target=https%3A%2F%2Fgithub.com%2Fzlyadvocate%2Fstice&amp;scene=im&amp;aid=582478&amp;lang=zh">https://github.com/zlyadvocate/stice</a>
License: Mozilla Public License 2.0</p></blockquote><!--EndFragment-->
</body>
</html>> **stice is experimental software, NOT production‑ready**, for prototyping and specialized network scenarios only.

## 0. What is ICE‑TCP / TCP‑STUN (RFC6544)

libdatachannel defaults to **libjuice** as its ICE backend, which is UDP‑only. It cannot generate or process TCP ICE candidates.

**ICE‑TCP (RFC6544)** brings full ICE workflow over TCP transportIETF Datat...:

1. Gather TCP‑type host candidates (`tcptype active/passive/simultaneous‑open`)
2. Send STUN Binding requests over established TCP connections for **TCP‑STUN connectivity checks**
3. Establish direct peer‑to‑peer TCP hole‑punching without any TURN relay server
4. UDP and TCP candidates can co‑exist; ICE agent selects the best available path automatically

> 
> Important distinction of two frequently‑confused specifications

表格

| Technology | Description |
| --- | --- |
| **ICE‑TCP RFC6544 (TCP‑STUN)** | P2P direct TCP candidates, STUN connectivity‑check over TCP. **No TURN server required**, direct NAT hole‑punching. |
| **RFC6062 TURN‑TCP allocation** | Relayed TCP traffic via a TURN server, covered in another wiki article. |

libjuice limitation: Even if you set `?transport=tcp` for TURN server, **only TURN control signalling runs over TCP**. ICE connectivity checks and peer candidates are still UDP‑based, you cannot achieve direct TCP P2P hole‑punching.

### Suitable scenarios

- Strict corporate firewalls where **all UDP traffic is blocked, only TCP outbound is allowed**
- Native‑to‑native peer communication requiring direct TCP hole‑punching without consuming TURN relay bandwidth
- Mixed‑network environments: use both UDP and TCP candidates; ICE picks the working path.

> 
> ⚠️ **Web browsers do NOT support RFC6544 ICE‑TCP candidates**. ICE‑TCP only works between native applications. Browser peers will ignore all TCP‑typed candidates and fall back to UDP / TURN relay.

## 1. Architecture overview

```
Application business code (libdatachannel public API unchanged)
        ↓
libdatachannel (PeerConnection, DataChannel, SDP / Signaling)
        ↓
stice juice_compat.cpp — libjuice‑compatible ABI shim layer
        ↓
stice core library: RFC6544 ICE‑TCP implementation, TCPMux multiplexing, TCP‑STUN connectivity checks
        ↓
TCP socket multiplexing IO backend (epoll / IOCP / select)
```

> 
> Business code, SDP exchange and signalling logic **require zero source‑code changes**. Only swap the ICE backend at compile‑time.

## 2. Build & Integration

### 2.1 Fetch source repositories

```
git clone https://github.com/zlyadvocate/stice.git third_party/stice
git clone https://github.com/paullouisageneau/libdatachannel.git third_party/libdatachannel
```

### 2.2 CMake configuration: replace libjuice with stice

```
cmake_minimum_required(VERSION 3.16)
project(stice_icetcp_demo LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# stice build options
option(STICE_BUILD_TESTS OFF)
option(STICE_BUILD_STSERVER OFF)
add_subdirectory(third_party/stice)

# libdatachannel config: use external stice instead of bundled libjuice
option(USE_NICE OFF)
option(BUILD_EXAMPLES OFF)
option(BUILD_TESTS OFF)

# Critical: libdatachannel looks for LibJuice::LibJuice target, exported by stice compat layer
set(RTC_SYSTEM_JUICE ON CACHE BOOL "Use stice as libjuice‑compatible ICE backend")
add_subdirectory(third_party/libdatachannel)

add_executable(demo main.cpp)
target_link_libraries(demo PRIVATE datachannel-static LibJuice::LibJuiceStatic)
```

### 2.3 Compile project

```
cmake -B build -S . -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(nproc)
```

## 3. stice ICE‑TCP background

stice implements all three `tcptype` modes defined in RFC6544:

- `active`: peer actively opens outgoing TCP connections
- `passive`: local socket listens for incoming TCP connections
- `so` (simultaneous‑open): both peers initiate outbound connections at the same time

Inside `juice_compat.cpp`, stice automatically generates TCP‑type host candidates. SDP output will contain candidates with `tcptype` attribute:

```
a=candidate:xxxx 1 tcp 1000 ... tcptype active generation 0
a=candidate:xxxx 1 tcp 1000 ... tcptype passive generation 0
a=candidate:xxxx 1 tcp 1000 ... tcptype so generation 0
```

ICE connectivity checks send standard STUN Binding requests over existing TCP connections, this is exactly **TCP‑STUN**.
The upper‑level libdatachannel API remains unchanged; candidate gathering and Trickle‑ICE callbacks behave exactly as with original libjuice.

## 4. libdatachannel minimal example code

> 
> Application code is almost identical to original libjuice usage. No special API calls are needed; stice internally gathers TCP host candidates automatically.

```
#include <rtc/rtc.hpp>
#include <iostream>

int main()
{
    rtc::Configuration config;

    // STUN server for UDP server‑reflexive candidates
    config.iceServers.emplace_back("stun:stun.l.google.com:19302");

    auto pc = std::make_shared<rtc::PeerConnection>(config);

    pc->onGatheringStateChange([](rtc::PeerConnection::GatheringState s) {
        std::cout << "GatheringState: " << static_cast<int>(s) << std::endl;
    });

    pc->onIceCandidate([](rtc::Candidate cand) {
        // Send candidate to remote peer via your signalling
        std::cout << "Candidate: " << cand.candidate() << "\n";
    });

    pc->onStateChange([](rtc::PeerConnection::State state) {
        std::cout << "PeerConnection state: " << rtc::to_string(state) << std::endl;
    });

    pc->onDataChannel([](std::shared_ptr<rtc::DataChannel> dc) {
        dc->onOpen([](){
            std::cout << "DataChannel open, transport may run over ICE‑TCP direct P2P\n";
        });
        dc->onMessage([](auto msg) {
            if(std::holds_alternative<std::string>(msg)) {
                std::cout << "recv: " << std::get<std::string>(msg) << std::endl;
            }
        });
    });

    // SDP offer / answer signalling workflow remains unchanged
    // auto offer = pc->createOffer();
    // pc->setLocalDescription(offer);

    return 0;
}
```

### Verify whether ICE‑TCP path is selected

Observe candidate log entries, look for `proto=tcp`:

```
Candidate: candidate:... typ host proto tcp tcptype active ...
```

A successful connection with `proto=tcp` host candidate means communication runs on direct TCP socket, **without passing any TURN relay server**.

> 
> Note: ICE will prefer higher‑priority UDP candidates by default. To force TCP‑only testing, block all UDP traffic on your test firewall and keep TCP outbound open.

## 5. Validate RFC6544 via stice unit tests

stice Tier‑1 unit tests verify candidate parsing, priority calculation and TCP‑STUN logic:

```
ctest --test-dir build/third_party/stice -R test_candidate --output-on-failure
ctest --test-dir build/third_party/stice -R test_pairing_strategy --output-on-failure
```

## 6. End‑to‑end test procedure (simulate UDP‑blocked firewall)

1. On both test machines, configure firewall to fully block UDP outbound traffic; allow TCP outbound only.
2. Both binaries must link stice as ICE backend.
3. Exchange SDP descriptions and Trickle‑ICE candidates via your signalling service.
4. Check logs for host candidates with `proto=tcp`.
5. PeerConnection enters connected state and DataChannel can exchange messages: this confirms successful ICE‑TCP (TCP‑STUN) direct hole‑punching.

> 
> Both peers **must use stice** to activate RFC6544 ICE‑TCP. If one peer is a web browser, browser will ignore all TCP‑typed candidates and fall back to UDP or TURN relay.

## 7. Known limitations of ICE‑TCP (RFC6544)

1. **Web browsers have zero support for RFC6544 TCP candidates**. ICE‑TCP works native‑to‑native only.
2. TCP brings inherent retransmission and congestion control overhead, higher latency than UDP; better suited for non‑ultra‑low‑latency DataChannel workloads.
3. TCP NAT hole‑punching success rate varies heavily across symmetric NAT devices. Some network environments still require TURN relay as fallback.
4. stice is experimental. Stress‑testing is required for high‑concurrency TCP candidate / TCPMux scenarios.
5. libdatachannel upper‑layer DTLS‑SCTP stack is fully compatible with TCP underlying transport with zero modifications.

## 8. Comparison: RFC6544 ICE‑TCP versus RFC6062 TURN‑TCP

表格

| Item | ICE‑TCP RFC6544 (TCP‑STUN) | RFC6062 TURN‑TCP allocation |
| --- | --- | --- |
| Link type | Direct P2P, **no relay server** | Traffic relayed through TURN server |
| Requires TURN server | No | Yes |
| Primary use‑case | UDP‑blocked networks, direct TCP hole‑punching between native peers | Fallback relay when P2P hole‑punching fails |
| SDP candidate type | host / srflx with `proto=tcp` | relay with `proto=tcp` |
| Peer prerequisites | Both peers must implement RFC6544 (stice) | Both peers use stice; stserver supports RFC6062 |

> 
> stice implements both specifications completely:
> 
> 
> - RFC6544 ICE‑TCP for direct TCP P2P hole‑punching
> - RFC6062 for TURN‑TCP relayed traffic
> libdatachannel application code stays identical; you get both capabilities after swapping backend at compile‑time.

## 9. Frequently Asked Questions

### Q: Why cannot libjuice implement TCP‑STUN?

libjuice is designed as a **UDP‑only ICE implementation**. It contains no code path for TCP candidates or TCP‑based connectivity checks, it simply discards TCP transport candidates.

### Q: Does `turn:xxx?transport=tcp` mean I am using ICE‑TCP RFC6544?

**No**. `?transport=tcp` only makes the control signalling between client and TURN server run over TCP. ICE connectivity checks and peer‑to‑peer candidates still use UDP datagrams. This is NOT RFC6544 direct TCP‑STUN hole‑punching.

### Q: Do I need to modify libdatachannel source code to enable ICE‑TCP?

No changes required. The `juice_compat.cpp` shim automatically generates `active/passive/so` TCP host candidates and exports them to SDP. libdatachannel upper‑level API is fully transparent.

## 10. Summary

By leveraging stice’s libjuice‑compatible shim layer, you can equip libdatachannel with **RFC6544 ICE‑TCP (TCP‑STUN)** capability, achieving native‑to‑native direct TCP hole‑punching for harsh network environments where UDP is completely blocked.

- Zero modifications for application‑level business code; replace ICE backend only during compilation.
- Clear separation: direct P2P ICE‑TCP (RFC6544) vs relayed TURN‑TCP (RFC6062).
- Only works for native application‑to‑native‑application communication; browsers do not support this IETF standard.

> 
> Repository: [[https://github.com/zlyadvocate/stice](https://link.wtturl.cn/?target=https%3A%2F%2Fgithub.com%2Fzlyadvocate%2Fstice&scene=im&aid=582478&lang=zh)](https://link.wtturl.cn/?target=https%3A%2F%2Fgithub.com%2Fzlyadvocate%2Fstice&scene=im&aid=582478&lang=zh)
> License: Mozilla Public License 2.0