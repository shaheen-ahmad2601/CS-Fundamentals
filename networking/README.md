<div align="center">

# 🌐 Networking Playbook

**Part of [CS Fundamentals](../) · How bytes get from your code to a server across the world and back.**

*Visual · Concise · Engineer-focused*

</div>

---

## 📑 Contents

1. [The Big Picture](#1-the-big-picture)
2. [Layers & Encapsulation](#2-layers--encapsulation)
3. [Addressing: MAC, IP, Ports & NAT](#3-addressing-mac-ip-ports--nat)
4. [Network Devices](#4-network-devices)
5. [DNS: The Internet's Phonebook](#5-dns-the-internets-phonebook)
6. [TCP vs UDP](#6-tcp-vs-udp)
7. [TLS & HTTPS](#7-tls--https)
8. [HTTP/1.1 → 2 → 3](#8-http11--2--3)
9. [Real-Time Communication](#9-real-time-communication)
10. [Load Balancers, Proxies & CDNs](#10-load-balancers-proxies--cdns)
11. [End-to-End: What Happens When You Hit Enter](#11-end-to-end-what-happens-when-you-hit-enter)
12. [🧠 Knowledge: Latency, Bandwidth & Real Numbers](#12--knowledge-latency-bandwidth--real-numbers)
13. [Debugging & Cheat Sheet](#13-debugging--cheat-sheet)

---

## 1. The Big Picture

A **network** is computers exchanging data by agreed rules called **protocols**. The **Internet** is a network of networks: tens of thousands of independently run networks (ISPs, clouds, universities) that agree to carry each other's traffic.

Three ideas explain almost everything:

| Idea | Meaning |
|---|---|
| **Packet switching** | Data is chopped into small packets (~1,500 bytes) that travel independently and get reassembled. There is no dedicated wire between you and the server. |
| **Layering** | Each protocol solves one problem and relies on the layer below. HTTP doesn't care whether it runs over Wi-Fi or fiber. |
| **Best effort** | The core network (IP) promises nothing: packets can be lost, duplicated or reordered. Reliability is added *on top* by TCP, at the endpoints. |

<p align="center"><img src="assets/request-journey.svg" alt="How a request travels the internet" width="850"/></p>

---

## 2. Layers & Encapsulation

<p align="center"><img src="assets/network-layers.svg" alt="Network layers and encapsulation" width="850"/></p>

| Layer (TCP/IP) | Job | Address used | Question it answers |
|---|---|---|---|
| **Application** | What the data *means* | URL, hostname | "What do I want?" |
| **Transport** | Process-to-process delivery, reliability | **Port** | "Which program on that machine?" |
| **Internet** | Host-to-host delivery across networks | **IP address** | "Which machine on Earth?" |
| **Link** | Hop-to-hop delivery on one local network | **MAC address** | "Which device on this wire / Wi-Fi?" |

> **OSI vs TCP/IP:** OSI's 7 layers are a teaching model; the Internet actually runs the 4-layer TCP/IP model. You will still hear OSI numbers everywhere: "L4 load balancer" (TCP), "L7 load balancer" (HTTP).

---

## 3. Addressing: MAC, IP, Ports & NAT

### IP addresses

| | IPv4 | IPv6 |
|---|---|---|
| Size | 32 bits → ~4.3 billion | 128 bits → effectively unlimited |
| Looks like | `142.250.183.14` | `2404:6800:4007:81a::200e` |
| Status | Exhausted; kept alive by NAT | Growing fast; India is among the highest-adoption countries (mobile networks especially) |

**CIDR notation:** `10.0.0.0/16` means the first 16 bits are the *network*, the rest are *hosts* → 2¹⁶ = 65,536 addresses. Bigger number after `/` = smaller network.

| Range | Purpose |
|---|---|
| `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | **Private:** home and office LANs, cloud VPCs. Not routable on the Internet. |
| `127.0.0.1` (`::1`) | **Loopback:** this machine |
| `0.0.0.0` | "All interfaces" when a server binds to it. Why `uvicorn --host 0.0.0.0` is reachable from outside and `127.0.0.1` isn't. |
| `100.64.0.0/10` | **CGNAT:** your ISP NATs you *again*. Why port forwarding often fails on Indian broadband. |

### Ports

A port (0–65535) identifies **which process** gets the data. A connection is uniquely identified by the **5-tuple**: `(protocol, src IP, src port, dst IP, dst port)`.

| Port | Service | Port | Service |
|---|---|---|---|
| 22 | SSH | 443 | HTTPS (TCP), HTTP/3 (UDP) |
| 53 | DNS | 5432 | PostgreSQL |
| 80 | HTTP | 6379 | Redis |
| 123 | NTP (time) | 8000 / 3000 | Typical dev servers (FastAPI, Next.js) |

### NAT (Network Address Translation)

Your whole home shares **one public IP**. The router rewrites outgoing packets and remembers the mapping so replies find their way back:

```mermaid
flowchart LR
    A["Laptop<br/>192.168.1.24:51000"] -->|src rewritten| R{{"Router NAT table<br/>192.168.1.24:51000 ↔ 49.36.10.5:62001"}}
    P["Phone<br/>192.168.1.31:50500"] -->|src rewritten| R
    R -->|"src = 49.36.10.5:62001"| S["Server<br/>142.250.183.14:443"]
    S -->|"reply to 49.36.10.5:62001"| R
```

> **Consequence:** outbound connections just work; **inbound** ones don't, because the router has no mapping for a stranger. That's why your laptop can't directly host a public server, and why tools like ngrok, Cloudflare Tunnel or WebRTC's STUN/TURN exist.

---

## 4. Network Devices

| Device | Layer | Decides using | Job |
|---|---|---|---|
| **Switch** | L2 | MAC address | Connects devices *within* one LAN |
| **Router** | L3 | IP address + routing table | Moves packets *between* networks |
| **Wi-Fi access point** | L2 | MAC | Bridges radio to the wired LAN |
| **Firewall** | L3–L4 (or L7) | IP, port, protocol, state | Allows or blocks traffic by rules |
| **Load balancer** | L4 or L7 | Port, or HTTP path/headers | Spreads traffic across servers |
| **Reverse proxy** | L7 | HTTP | Sits in front of servers: TLS, caching, routing (Nginx, Envoy) |
| **NAT gateway** | L3–L4 | IP + port | Gives private hosts outbound Internet access |

**Two protocols run silently on every LAN:**
- **DHCP:** when you join Wi-Fi, a server hands you an IP, subnet, gateway and DNS server.
- **ARP:** turns "I need to reach 192.168.1.1" into "its MAC is `a4:2b:…`" so the frame can be addressed.

---

## 5. DNS: The Internet's Phonebook

DNS turns `api.openai.com` into an IP address. It is a **distributed, hierarchical, heavily cached** database.

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser / OS cache
    participant R as Recursive resolver (ISP, 1.1.1.1, 8.8.8.8)
    participant Root as Root server
    participant TLD as .com TLD server
    participant Auth as Authoritative NS (example.com)
    B->>R: Where is api.example.com?
    Note over R: Cache miss, start at the top
    R->>Root: api.example.com?
    Root-->>R: Ask the .com servers
    R->>TLD: api.example.com?
    TLD-->>R: Ask ns1.example.com
    R->>Auth: api.example.com?
    Auth-->>R: A 93.184.216.34 (TTL 300s)
    R-->>B: 93.184.216.34 (cached for 300s)
```

| Record | Maps | Example |
|---|---|---|
| **A / AAAA** | Name → IPv4 / IPv6 | `api.example.com → 93.184.216.34` |
| **CNAME** | Name → another name (alias) | `www → example.netlify.app` |
| **MX** | Domain → mail server | `example.com → mail.google.com` |
| **TXT** | Free text: verification, SPF, DKIM | `"v=spf1 include:_spf.google.com"` |
| **NS** | Which servers are authoritative | `example.com → ns1.cloudflare.com` |

> **TTL is a trade-off.** Low TTL (60s) = quick failover but more lookups. High TTL (1 day) = fast and cheap, but a bad record lingers for a day. Lower the TTL *before* a planned migration. And when something breaks: "It's always DNS."

---

## 6. TCP vs UDP

<p align="center"><img src="assets/tcp-handshake.svg" alt="TCP connection lifecycle" width="850"/></p>

| | **TCP** | **UDP** |
|---|---|---|
| Connection | Handshake first | None; just send |
| Reliability | Retransmits lost data, guarantees order | Fire and forget |
| Flow / congestion control | Yes | No (the app must handle it) |
| Header | 20+ bytes | 8 bytes |
| Analogy | Registered post with tracking | Shouting across a room |
| Used by | HTTP/1.1 & 2, SSH, databases, email | DNS, video calls, gaming, **QUIC / HTTP/3** |

**How TCP stays reliable and fair**

| Mechanism | What it does |
|---|---|
| **Sequence numbers + ACKs** | Every byte is numbered; the receiver acknowledges what arrived; gaps get retransmitted |
| **Flow control** | The receiver advertises a *window*: "I can take N more bytes", so a fast sender can't drown a slow receiver |
| **Congestion control** | Starts slow, ramps up exponentially (**slow start**), backs off on loss. Algorithms: CUBIC (Linux default), BBR (Google) |
| **TIME_WAIT** | After closing, the closer's side waits (~60s on Linux) so stray old packets can't corrupt a new connection |

> **Why this matters for you:** a fresh TCP connection starts slow, so **reuse connections**. Use a shared `httpx.AsyncClient` / `requests.Session` and DB **connection pools** instead of opening a new connection per request. Thousands of sockets in `TIME_WAIT` are the classic sign you're not.

---

## 7. TLS & HTTPS

**TLS** gives three guarantees on top of TCP: **encryption** (nobody can read it), **integrity** (nobody can alter it) and **authentication** (you're really talking to `bank.com`).

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: TCP handshake already done (1 RTT)
    C->>S: ClientHello: TLS versions, ciphers, key share
    S->>C: ServerHello + key share, certificate, Finished
    Note over C: Verify certificate chain against trusted CAs, derive shared keys
    C->>S: Finished + first encrypted HTTP request
    Note over C,S: TLS 1.3 = 1 RTT (TLS 1.2 needed 2). Resumption can do 0-RTT.
```

| Concept | In one line |
|---|---|
| **Asymmetric crypto** (RSA, ECDHE) | Used only in the handshake to agree on a secret safely |
| **Symmetric crypto** (AES-GCM, ChaCha20) | Encrypts the actual data, because it's ~1000× faster |
| **Certificate** | Server's public key + domain name, signed by a **Certificate Authority** your OS trusts |
| **Forward secrecy** | Fresh keys per session, so a stolen server key can't decrypt past traffic |
| **SNI** | Client says which hostname it wants, so one IP can serve many HTTPS sites |
| **mTLS** | *Both* sides present certificates. Common between microservices. |

---

## 8. HTTP/1.1 → 2 → 3

<p align="center"><img src="assets/http-evolution.svg" alt="HTTP evolution" width="850"/></p>

**HTTP essentials**

| Method | Meaning | Idempotent? |
|---|---|---|
| `GET` | Read | ✅ |
| `POST` | Create / trigger action | ❌ |
| `PUT` | Replace | ✅ |
| `PATCH` | Partial update | ❌ (usually) |
| `DELETE` | Remove | ✅ |

| Status | Meaning | Common ones |
|---|---|---|
| **2xx** | Success | 200 OK, 201 Created, 204 No Content |
| **3xx** | Redirect | 301 Permanent, 302/307 Temporary, 304 Not Modified (cache) |
| **4xx** | *Client's* fault | 400 Bad Request, 401 Unauthenticated, 403 Forbidden, 404, 409 Conflict, 422 Validation, **429 Rate limited** |
| **5xx** | *Server's* fault | 500 Internal, 502 Bad Gateway, 503 Unavailable, **504 Gateway Timeout** |

> **502 vs 504:** both come from a proxy or load balancer *in front of* your app. **502** = your app returned garbage or refused the connection (crashed, wrong port). **504** = your app was too slow to answer. Debug them differently.

---

## 9. Real-Time Communication

HTTP is request → response. Pushing data *from* the server needs one of these:

| Technique | How | Direction | Best for |
|---|---|---|---|
| **Short polling** | Client asks every N seconds | Client → server | Simple, low-frequency updates |
| **Long polling** | Server holds the request open until there's news | Server → client | Legacy fallback |
| **SSE (Server-Sent Events)** | One long HTTP response that streams `data:` lines | **Server → client** | **LLM token streaming**, notifications, live feeds |
| **WebSocket** | HTTP "Upgrade" to a persistent bi-directional socket | **Both ways** | Chat, multiplayer, collaborative editing |
| **gRPC** | Protobuf over HTTP/2 streams | Both ways | Service-to-service calls |
| **WebRTC** | Peer-to-peer over UDP | Both ways | Video and voice calls |

```mermaid
sequenceDiagram
    participant UI as Chat UI
    participant API as FastAPI
    participant LLM as LLM provider
    UI->>API: POST /chat (Accept: text/event-stream)
    API->>LLM: stream=True
    loop For every token
        LLM-->>API: token
        API-->>UI: data: {"token": "Hel"}
    end
    API-->>UI: data: [DONE]
```

> **Rule of thumb:** server pushes only (ChatGPT-style streaming) → **SSE**. It's plain HTTP, so it works through proxies and auto-reconnects. Need the client to talk back constantly → **WebSocket**. Watch for proxies (Nginx, ALB) buffering or timing out long responses.

---

## 10. Load Balancers, Proxies & CDNs

```mermaid
flowchart LR
    U[Users] --> CDN["CDN edge<br/>static files cached near users"]
    CDN -->|cache miss / dynamic| LB{"Load balancer<br/>TLS termination"}
    LB --> A1[App 1]
    LB --> A2[App 2]
    LB --> A3[App 3]
    A1 & A2 & A3 --> DB[(Database)]
    HC[Health checks] -.-> A1 & A2 & A3
```

| | **L4 load balancer** | **L7 load balancer** |
|---|---|---|
| Sees | IP + port only | Full HTTP: path, headers, cookies |
| Can route `/api` vs `/static`? | ❌ | ✅ |
| Speed | Faster, simpler | Smarter, more CPU |
| Examples | AWS NLB | AWS ALB, Nginx, Envoy, Traefik |

**Balancing algorithms:** round robin · least connections · weighted · IP hash / sticky sessions (prefer stateless apps over sticky sessions).

**Forward vs reverse proxy:** a **forward proxy** acts for *clients* (corporate proxy, VPN). A **reverse proxy** acts for *servers* (Nginx in front of your FastAPI). Clients never know the real server.

**CDN:** copies of your content on servers in hundreds of cities. A user in Bangalore gets your JS bundle from a Bangalore edge (~5 ms away) instead of `us-east-1` (~250 ms away).

---

## 11. End-to-End: What Happens When You Hit Enter

Typing `https://api.example.com/users` and pressing Enter:

```mermaid
sequenceDiagram
    autonumber
    participant Br as Browser
    participant OS as OS / Network stack
    participant DNS as DNS resolver
    participant LB as Load balancer
    participant App as App server
    Br->>Br: Parse URL, check HSTS and HTTP cache
    Br->>OS: Resolve api.example.com
    OS->>DNS: Query (if not cached)
    DNS-->>OS: 93.184.216.34
    OS->>LB: TCP handshake SYN, SYN-ACK, ACK (1 RTT)
    OS->>LB: TLS 1.3 handshake, verify certificate (1 RTT)
    Br->>LB: GET /users (encrypted)
    LB->>App: Forward to a healthy instance
    App->>App: Route, auth, query DB, serialize JSON
    App-->>LB: 200 OK + JSON
    LB-->>Br: Response (compressed, encrypted)
    Br->>Br: Decrypt, decompress, parse, render
    Note over Br,LB: Connection kept alive for the next request
```

Underneath every arrow: data is split into TCP segments, wrapped in IP packets, wrapped in Ethernet/Wi-Fi frames, NAT-rewritten at your router, routed hop by hop across ISPs, and unwrapped in reverse at the other end.

---

## 12. 🧠 Knowledge: Latency, Bandwidth & Real Numbers

> All numbers are **rough working estimates** for planning. Real values vary by ISP, route and time of day.

### 12.1 Latency vs bandwidth: not the same thing

| | **Latency** | **Bandwidth** |
|---|---|---|
| Is | How long one bit takes to arrive (ms) | How many bits per second fit through (Mbps) |
| Analogy | Length of the highway | Number of lanes |
| Fixed by | Distance and the speed of light | Paying for a bigger pipe |
| Dominates | Small requests: APIs, page loads, gaming | Big transfers: downloads, video |

> **The physics floor:** light in fiber travels ~200,000 km/s → **~1 ms per 100 km of round trip**. No upgrade fixes distance. The only cure is moving data closer: CDNs, edge regions, caching.

### 12.2 Round-trip times from India (approx.)

| Path | RTT |
|---|---|
| Same machine (localhost) | < 0.1 ms |
| Same data center / AWS availability zone | ~0.2–0.5 ms |
| Between AWS AZs in one region | ~1–2 ms |
| Home Wi-Fi to your router | ~1–5 ms |
| Bangalore ↔ Mumbai (`ap-south-1`) | ~15–30 ms |
| India ↔ Singapore | ~40–70 ms |
| India ↔ Europe | ~120–160 ms |
| India ↔ US East | ~200–250 ms |
| India ↔ US West | ~230–280 ms |
| Geostationary satellite | ~600 ms+ |

**Why it compounds:** a new HTTPS connection to the US costs **DNS + TCP + TLS ≈ 3 RTT ≈ 750 ms** before your first byte, and that's before your server does any work. Hence: keep-alive, connection pooling, HTTP/3, and deploying in `ap-south-1` for Indian users.

### 12.3 Bandwidth needed for common tasks

| Task | Bandwidth needed | What actually matters |
|---|---|---|
| Web browsing, email | 1–5 Mbps | Latency |
| LLM chat via API (ChatGPT, Claude) | < 0.1 Mbps | Latency + model's time-to-first-token |
| Video call 720p / 1080p | ~1.5–3 / ~3–4 Mbps (each way) | Latency, jitter, **upload** speed |
| Streaming HD / 4K | ~5 / ~15–25 Mbps | Steady bandwidth |
| Online gaming | ~1–3 Mbps | Latency (< 50 ms) and jitter |
| Cloud dev (SSH, remote VS Code) | ~1 Mbps | Latency |
| Pushing Docker images / large git repos | 20+ Mbps **upload** | Upload is often 5–10× slower than download |

### 12.4 Bits vs bytes and real download times

ISPs sell **megabits** (Mb), file sizes are in **megabytes** (MB). **Divide by 8.** A 100 Mbps plan downloads at ~12 MB/s at best.

| Download | 50 Mbps | 100 Mbps | 1 Gbps |
|---|---|---|---|
| 500 MB Docker image | ~1.5 min | ~40 s | ~4 s |
| 4.5 GB (7–8B LLM, Q4) | ~12 min | ~6 min | ~40 s |
| 40 GB (70B LLM, Q4) | ~1.8 h | ~55 min | ~5.5 min |

### 12.5 Formulas worth knowing

```
Transfer time        ≈ RTTs for setup + (size ÷ bandwidth)
Bandwidth-delay      = bandwidth × RTT = data "in flight" needed to fill the pipe
  e.g. 100 Mbps × 250 ms = 25 Mbit ≈ 3 MB must be in flight, which is why a single
       TCP connection to the US often can't reach full speed (window too small)
Packets per request  ≈ size ÷ ~1,460 bytes (MSS on a 1,500-byte MTU)
```

---

## 13. Debugging & Cheat Sheet

**"I can't reach the service": debug bottom-up**

```mermaid
flowchart TD
    A[Can't reach api.example.com] --> B{"DNS resolves?<br/>dig api.example.com"}
    B -->|No| B1[Fix DNS record, TTL, or resolver]
    B -->|Yes| C{"Host reachable?<br/>ping / traceroute"}
    C -->|No| C1[Routing, VPN, or host down<br/>note: many hosts block ping]
    C -->|Yes| D{"Port open?<br/>nc -vz host 443"}
    D -->|No| D1[Firewall, security group,<br/>or app not listening / bound to 127.0.0.1]
    D -->|Yes| E{"TLS OK?<br/>openssl s_client -connect host:443"}
    E -->|No| E1[Expired or wrong certificate, SNI]
    E -->|Yes| F{"HTTP OK?<br/>curl -v https://host/health"}
    F -->|4xx| F1[Auth, path, payload, CORS]
    F -->|5xx| F2[App logs: 502 = crashed, 504 = slow]
```

| Task | Command |
|---|---|
| DNS lookup | `dig api.example.com +short` · `nslookup api.example.com` |
| Reachability + latency | `ping -c 4 host` |
| Path and per-hop latency | `traceroute host` (Windows: `tracert`) · `mtr host` |
| Is a port open? | `nc -vz host 443` |
| Full HTTP request with timings | `curl -v https://host` · `curl -w "%{time_connect} %{time_starttransfer}\n" -o /dev/null -s https://host` |
| Inspect a TLS certificate | `openssl s_client -connect host:443 -servername host` |
| What's listening on my machine | `ss -tulpn` (Linux) · `lsof -i -P` (macOS) · `netstat -ano` (Windows) |
| My IPs and routes | `ip addr`, `ip route` · `ifconfig` · `ipconfig` |
| Capture packets | `tcpdump -i any port 443` · Wireshark |
| Count TIME_WAIT sockets | `ss -tan state time-wait \| wc -l` |

### 🔑 Ten things to remember

1. The Internet is **best effort**; reliability is built at the endpoints (TCP).
2. **IP** finds the machine, **port** finds the process, **MAC** finds the next hop.
3. **NAT** is why outbound works and inbound doesn't.
4. **DNS** is cached everywhere. Mind the TTL.
5. Every new HTTPS connection costs **~2–3 RTT** before the first byte. **Reuse connections.**
6. **HTTP/2** fixed app-level head-of-line blocking; **HTTP/3 (QUIC)** fixed the TCP-level kind.
7. **SSE** for server→client streams (LLM tokens), **WebSocket** for two-way.
8. **502** = upstream broken, **504** = upstream slow.
9. **Latency** is set by distance; **bandwidth** by the pipe. Speed of light ≈ 1 ms per 100 km of round trip.
10. ISPs sell **bits**, files are **bytes**: divide by 8.

---

## 📚 Further Reading

- [**High Performance Browser Networking**](https://hpbn.co/) by Ilya Grigorik, free online and the best practical networking book
- [**Computer Networking: A Top-Down Approach**](https://gaia.cs.umass.edu/kurose_ross/index.php) by Kurose & Ross
- [**How DNS Works**](https://howdns.works/), an illustrated comic
- [**Cloudflare Learning Center**](https://www.cloudflare.com/learning/): clear explainers on DNS, TLS, CDNs and DDoS

<div align="center">

---

⬅️ [Operating Systems](../operating-systems/) · [Back to index](../)

</div>
