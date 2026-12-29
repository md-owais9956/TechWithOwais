---
title: "VADNEX : VADER'S NETWORK EXPLORER"
description: "Building a Network Monitoring and Intelligence Platform"
pubDate: "2026-12-29"
heroImage: "../../assets/Vadnex.png"
---
# VADNEX: Vader's Network Explorer — Building a Network Monitoring and Intelligence Platform

### Understand Your Network. Explore Every Connection.

Networks are everywhere. Every application we use, every website we visit, and almost every digital interaction depends on data travelling across a network.

But what actually happens behind the scenes?

How do devices communicate? Which protocols are being used? Where is the traffic going? Are there suspicious connection patterns? And what happens when something unusual starts happening inside a network?

These questions inspired me to build **VADNEX — Vader's Network Explorer**.

VADNEX is a network monitoring and analysis platform designed to capture, inspect, process, and visualize network traffic. It combines a high-performance C++ packet engine with a Python backend and a modern web interface to turn raw network packets into understandable information.

This project is not just about displaying packets. It is about understanding network behaviour.

In this article, I'll walk through the architecture, technologies, core engineering concepts, implementation approach, setup process, and some of the challenges behind building VADNEX.

---

# 1. What Is VADNEX?

**VADNEX (Vader's Network Explorer)** is a network monitoring and intelligence platform that allows users to inspect network traffic and understand what is happening across a network.

It supports two primary modes of operation:

- **Live Capture:** Capture network packets directly from a network interface.
- **Offline Analysis:** Load existing PCAP or PCAPNG files and analyse previously captured traffic.

The platform processes packets, extracts protocol information, tracks traffic statistics, identifies devices and endpoints, and detects potentially suspicious network behaviour.

Instead of forcing users to understand raw packet bytes, VADNEX presents useful information through a web-based dashboard.

### What can VADNEX do?

- Capture live network traffic.
- Analyse PCAP and PCAPNG files.
- Decode common network protocols.
- Track packet and traffic statistics.
- Identify network devices and endpoints.
- Analyse conversations between network endpoints.
- Detect suspicious traffic patterns using rule-based detection.
- Display real-time updates through WebSockets.
- Provide an interactive dashboard for network exploration.

The idea is simple:

**Turn raw network traffic into meaningful network intelligence.**

---

# 2. Technology Stack

VADNEX uses multiple technologies, with each component responsible for a specific part of the system.

| Component | Technology | Responsibility |
|---|---|---|
| Packet Engine | C++20 | Packet capture, parsing and aggregation |
| Backend | Python, FastAPI | API, processing and application logic |
| Frontend | Next.js 16, React 19 | Dashboard and user interface |
| Language | TypeScript | Frontend type safety |
| Styling | Tailwind CSS 4 | UI styling |
| Database | SQLite | Persistent application data |
| ORM | SQLAlchemy 2 | Database interaction |
| Migrations | Alembic | Database schema management |
| Real-time Communication | WebSockets | Live dashboard updates |
| Build System | CMake | C++ engine compilation |
| C++ Testing | doctest / CTest | Engine testing |
| Backend Testing | pytest | API and backend testing |
| Frontend Testing | Vitest | Frontend testing |

One important architectural decision was to use C++ for packet processing rather than implementing the entire engine in Python.

Python is excellent for APIs, application logic, and integration. However, packet processing involves frequent byte-level operations, parsing, and aggregation.

C++ provides greater control over memory and performance for this part of the system.

---

# 3. System Architecture

Before discussing individual components, let's understand how everything communicates.

VADNEX follows a layered architecture.

```text
                  ┌──────────────────────────┐
                  │       Next.js UI         │
                  │                          │
                  │ Overview / Traffic       │
                  │ Packets / Devices        │
                  │ Alerts / Reports         │
                  └────────────┬─────────────┘
                               │
                       REST API / WebSocket
                               │
                  ┌────────────▼─────────────┐
                  │      FastAPI Backend     │
                  │                          │
                  │ API Routes               │
                  │ Detection Engine         │
                  │ Data Processing          │
                  │ Database Management      │
                  └────────────┬─────────────┘
                               │
                         NDJSON over
                       stdin / stdout pipes
                               │
                  ┌────────────▼─────────────┐
                  │       C++ Engine         │
                  │                          │
                  │ Capture                  │
                  │ Packet Parsing           │
                  │ Protocol Decoding        │
                  │ Aggregation              │
                  └────────────┬─────────────┘
                               │
                  ┌────────────▼─────────────┐
                  │    Network Interface     │
                  │       or PCAP File       │
                  └──────────────────────────┘
```

The workflow is:

1. The C++ engine captures or reads packets.
2. It parses packet headers and extracts relevant metadata.
3. It aggregates traffic statistics and produces structured events.
4. The FastAPI backend communicates with the engine through process pipes.
5. The backend validates and processes incoming events.
6. Data is stored in SQLite.
7. WebSocket connections deliver real-time updates.
8. The Next.js frontend displays the information.

This separation keeps packet processing independent from the web application.

---

# 4. The C++ Packet Engine

The packet engine is one of the most important parts of VADNEX.

Its responsibility is to interact with network traffic, read packet data, decode protocols, and generate structured information for the backend.

The engine is written in C++20.

## 4.1 Capture Sources

VADNEX uses an abstraction called `CaptureSource`.

The purpose of this abstraction is to separate the source of packet data from the actual packet-processing logic.

There are two primary implementations:

- `PcapLiveSource`
- `PcapFileSource`

The live source captures packets from a network interface.

The file source reads packets from an existing capture file.

Conceptually, the design looks like this:

```cpp
class CaptureSource {
public:
    virtual ~CaptureSource() = default;

    virtual bool open() = 0;
    virtual bool next(Packet& packet) = 0;
    virtual void close() = 0;
};
```

This is a simplified illustration of the abstraction.

The advantage is that the packet-processing pipeline does not need to know whether a packet came from a live interface or a file.

Both sources provide packet data to the same processing pipeline.

### Why is this useful?

Suppose we want to add another capture source in the future.

Without an abstraction, we might need to modify several parts of the packet engine.

With a common interface, we can introduce another implementation while keeping most of the processing logic unchanged.

## 4.2 Live Packet Capture

For live capture, VADNEX uses platform-specific packet capture libraries:

- **Npcap:** Windows
- **libpcap:** Linux

The capture libraries are dynamically loaded.

This design allows offline PCAP analysis to work without requiring live-capture libraries to be available.

On Linux, the engine can use libpcap to capture packets from an interface.

On Windows, Npcap provides the required packet capture functionality.

Live capture permissions depend on the operating system and capture driver configuration.

---

# 5. Understanding Packet Parsing

A network packet is not simply a collection of random bytes.

It contains structured information arranged into protocol headers and payloads.

For example, a typical Ethernet frame carrying an IPv4 TCP packet may contain:

```text
+-------------------------+
| Ethernet Header         |
+-------------------------+
| IPv4 Header             |
+-------------------------+
| TCP Header              |
+-------------------------+
| Application Data        |
+-------------------------+
```

Each layer provides different information.

### Ethernet Layer

The Ethernet header contains:

- Source MAC address
- Destination MAC address
- EtherType

EtherType helps identify the protocol carried inside the Ethernet frame.

### Network Layer

VADNEX supports IPv4 and IPv6.

The IP layer provides information such as:

- Source IP address
- Destination IP address
- TTL or Hop Limit
- Protocol information
- Packet length

### Transport Layer

The transport layer provides communication information.

VADNEX supports:

- TCP
- UDP
- ICMP
- ICMPv6

TCP and UDP headers provide source and destination ports, allowing the engine to identify communication endpoints.

### Application Layer

VADNEX extracts selected application-level metadata.

Supported protocols and information include:

| Protocol | Information Extracted |
|---|---|
| DNS | DNS-related metadata |
| DHCP | DHCP metadata |
| HTTP | Host and method |
| TLS | ClientHello SNI |
| mDNS | Multicast DNS metadata |

VADNEX does not decrypt encrypted application traffic.

For TLS, it can inspect selected metadata such as the Server Name Indication when available.

---

# 6. Safe Packet Parsing

One of the biggest challenges in packet analysis is handling malformed or incomplete packets.

Network data cannot always be trusted.

A packet may be truncated, malformed, or contain header lengths that do not match the available data.

Blindly reading bytes can cause out-of-bounds access and crashes.

To handle this, VADNEX uses a bounds-checked byte-reading approach through its `ByteReader` abstraction.

The central idea is simple:

**Never read data unless enough bytes are available.**

A simplified example:

```cpp
class ByteReader {
private:
    const uint8_t* data;
    size_t length;
    size_t position;

public:
    bool canRead(size_t count) const {
        return position + count <= length;
    }

    bool readU8(uint8_t& value) {
        if (!canRead(1)) {
            return false;
        }

        value = data[position++];
        return true;
    }
};
```

This example demonstrates the basic principle rather than reproducing the complete project implementation.

The actual parser also tracks failure state and distinguishes malformed input from truncated input.

### Why does this matter?

Imagine receiving a packet that claims its IP header is 60 bytes long but contains only 20 bytes.

A careless parser may attempt to access memory that does not belong to the packet.

A safe parser checks the available length before reading.

This makes packet processing more reliable when dealing with unpredictable network data.

### Additional Parsing Considerations

VADNEX also handles:

- IPv4 fragmentation.
- IPv6 extension headers.
- Non-initial IPv4 fragments, where transport headers cannot be decoded normally.
- Invalid header lengths.
- Truncated packets.
- Unsupported or unknown protocols.

IPv6 extension header traversal is bounded to a maximum of eight headers to prevent unbounded parsing.

The parser also applies limits to packet records and PCAPNG blocks.

---

# 7. PCAP and PCAPNG Support

Packet captures are commonly stored in PCAP or PCAPNG files.

These formats allow network traffic to be saved and analysed later.

VADNEX supports offline analysis of both formats.

### PCAP

Traditional PCAP files contain packet records with timestamps and captured packet data.

### PCAPNG

PCAPNG is a more flexible format that supports multiple interfaces and different block types.

VADNEX handles important PCAPNG blocks, including:

- Section Header Block (SHB)
- Interface Description Block (IDB)
- Enhanced Packet Block (EPB)
- Simple Packet Block (SPB)

This makes it possible to analyse saved network captures without requiring a live network interface.

Offline analysis is especially useful for debugging, testing, and examining previously recorded traffic.

---

# 8. Packet Aggregation and Statistics

Processing every packet individually is useful, but a network monitoring platform also needs an overview of traffic behaviour.

For example:

- How many packets are being received?
- How much data is being transferred?
- Which protocols are being used?
- How many endpoints are communicating?
- Is traffic increasing or decreasing?

VADNEX maintains traffic statistics and aggregation windows.

The engine uses one-second aggregation windows to produce traffic statistics.

An important distinction is that **aggregate statistics account for all processed packets**, while packet summaries sent to the backend are rate-limited.

The configured packet-summary rates are:

| Capture Mode | Packet Summary Rate |
|---|---:|
| Live Capture | 200 summaries/second |
| Offline File | 2,000 summaries/second |

This helps reduce unnecessary communication between the engine and backend.

For example, if a capture contains a very large number of packets, sending every packet to the web application could overwhelm the backend and frontend.

Instead, VADNEX can retain useful aggregate information while limiting the number of detailed packet summaries emitted.

---

# 9. Concurrency and Backpressure

A packet engine needs to handle incoming traffic efficiently.

If packet capture, parsing, aggregation, and output all happen in a single thread, one slow operation can affect the entire pipeline.

VADNEX uses separate execution responsibilities.

For live capture, the architecture includes:

1. Capture thread
2. Parsing and aggregation consumer
3. Output writer thread

A Single Producer, Single Consumer (SPSC) ring buffer connects the capture and processing stages.

```text
        Network Interface
                |
                v
        Capture Thread
                |
                v
        SPSC Ring Buffer
                |
                v
     Parsing / Aggregation
                |
                v
          Writer Thread
                |
                v
          Backend Process
```

The default ring buffer capacity is 8192 entries.

### What is an SPSC queue?

SPSC stands for Single Producer, Single Consumer.

It is a queue designed around one thread producing items and another thread consuming them.

In this case:

- The capture thread produces packet data.
- The processing thread consumes packet data.

This avoids requiring a general-purpose multi-producer, multi-consumer queue.

### What happens when the queue is full?

Live packet capture cannot always wait for the consumer.

If the queue is full, packets may be dropped and the corresponding counters are updated.

VADNEX tracks metrics such as:

- Received packets
- Processed packets
- Kernel or driver drops
- Queue drops
- Queue high-water mark
- Emitted and suppressed summaries
- Output drops

These counters are important because a monitoring system should not silently hide the fact that it is losing data.

For offline file processing, the engine applies backpressure differently. It waits when output is blocked rather than dropping summaries in the same way as the live capture path.

---

# 10. Communication Between C++ and Python

The C++ engine and Python backend run as separate processes.

The backend launches the engine as a child process and communicates with it using standard input and output pipes.

The communication format is NDJSON.

NDJSON stands for Newline Delimited JSON.

Each line contains one independent JSON object.

For example:

```json
{"type":"hello","version":"1.0"}
{"type":"stats","packets":1200,"bytes":84000}
{"type":"packet","src_ip":"192.168.1.10","dst_ip":"8.8.8.8"}
{"type":"bye"}
```

This makes communication relatively simple.

The backend can read one line at a time, parse the JSON, validate the data, and process the corresponding event.

### Engine Events

The communication protocol includes events such as:

| Event | Purpose |
|---|---|
| hello | Engine startup information |
| stats | Traffic statistics |
| packets | Packet summaries |
| error | Error information |
| bye | Engine shutdown |
| pong | Response to ping |

The backend can also send commands such as:

- `stop`
- `ping`

Using a structured message format keeps the two processes independent of their implementation languages.

The C++ engine does not need to know anything about FastAPI or React.

Similarly, the Python backend does not need to understand the internal details of packet parsing.

---

# 11. The FastAPI Backend

The Python backend acts as the central application layer.

It connects the packet engine with the database, REST API, detection services, and frontend.

Its responsibilities include:

- Starting and managing the engine process.
- Reading engine events.
- Validating incoming data.
- Processing packet summaries.
- Updating traffic statistics.
- Managing capture sessions.
- Storing information in SQLite.
- Running detection rules.
- Providing API endpoints.
- Broadcasting real-time updates.

FastAPI was selected because it provides a modern Python API framework with support for asynchronous operations and WebSockets.

### Why separate the backend from the engine?

The packet engine should focus on packet processing.

The backend should focus on application-level responsibilities.

This separation provides several advantages:

- Independent development.
- Easier testing.
- Clearer responsibilities.
- Better fault isolation.
- Easier integration with the frontend.

---

# 12. Database Design

VADNEX uses SQLite for persistent storage.

SQLAlchemy 2 handles database interaction, while Alembic manages schema migrations.

The database stores information needed for network monitoring and analysis.

Important tables include:

| Table | Purpose |
|---|---|
| capture_sessions | Capture session information |
| packets | Packet metadata |
| traffic_samples | Aggregated traffic statistics |
| session_endpoints | Endpoint information associated with sessions |
| session_names | Names associated with sessions |
| session_conversations | Conversation information |
| devices | Discovered devices |
| endpoints | Network endpoints |
| alerts | Detection alerts |
| settings | Application configuration |

The backend uses batch database writes through SQLAlchemy Core `executemany`.

The default batch threshold is 5,000 rows, with a one-second flush interval.

SQLite WAL mode is used to improve database concurrency behaviour.

### Why not store complete packet payloads?

VADNEX focuses on packet metadata and network behaviour rather than storing complete application payloads.

This reduces storage requirements and avoids collecting unnecessary content.

The platform is designed to provide useful network visibility without turning the database into a repository of captured application data.

---

# 13. Network Threat and Anomaly Detection

A monitoring platform becomes much more useful when it can identify unusual behaviour.

VADNEX includes a rule-based detection system.

It examines network activity and generates alerts when certain conditions are met.

These rules are explainable: an alert is generated because a defined condition was satisfied, rather than because an opaque model produced a prediction.

The detection service is implemented in:

`apps/api/app/services/detection.py`

### Detection Rules

Some of the configured detection conditions include:

| Detection | Trigger Condition |
|---|---|
| Port Scan | 50 distinct ports within 1 second |
| Host Sweep | 30 distinct hosts within 1 second |
| ARP Scan | 30 distinct ARP targets |
| SYN Flood | 500 SYN packets per second from one host |
| Traffic Spike | 5× EWMA baseline and at least 1 MB/s |
| DNS Failures | 30 NXDOMAIN responses per second |
| Malformed Traffic | 100 malformed packets per second |
| ARP Conflict | Conflicting ARP information |
| Capture Drops | Capture packet drops detected |
| New Device | Previously unseen device detected |

These are configurable detection thresholds, not guarantees that every attack or suspicious activity will be identified.

### Understanding Traffic Spikes with EWMA

VADNEX uses an Exponentially Weighted Moving Average (EWMA) baseline for traffic spike detection.

EWMA gives more importance to recent observations while retaining some influence from historical values.

The formula is:

\[
B_t=(1-\alpha)B_{t-1}+\alpha X_t
\]

Where:

- \(B_t\) = Updated baseline
- \(B_{t-1}\) = Previous baseline
- \(X_t\) = Current traffic measurement
- \(\alpha\) = Smoothing factor

VADNEX uses an alpha value of 0.05.

A traffic spike is detected when the current traffic is sufficiently higher than the baseline, while also meeting the minimum traffic threshold.

The baseline requires at least 30 windows before this detection is applied.

### Why Rule-Based Detection?

Rule-based detection has some useful advantages:

- The conditions are understandable.
- Alerts can explain why they were generated.
- Thresholds can be adjusted.
- Behaviour is easier to test.
- There is no need for a machine-learning training pipeline.

However, rule-based detection also has limitations.

It cannot automatically understand every type of attack, and unusual traffic does not always mean malicious activity.

The goal is to provide useful signals that help users investigate network behaviour.

---

# 14. Real-Time Communication with WebSockets

A network monitoring dashboard should not require users to refresh the page every time traffic changes.

VADNEX uses WebSockets to deliver real-time updates.

The backend exposes the live WebSocket endpoint:

`/ws/live`

The frontend maintains a shared live connection through a single `LiveProvider`.

The backend broadcasts events, and the frontend updates the relevant components.

Important event types include:

- `capture_state`
- `stats`
- `capture_progress`
- `packets`
- `alert`
- `heartbeat`

The frontend also supports reconnection with exponential backoff.

### What is exponential backoff?

Instead of reconnecting repeatedly at a fixed, extremely short interval, the client progressively increases the delay between reconnection attempts.

For example:

```text
Attempt 1: 1 second
Attempt 2: 2 seconds
Attempt 3: 4 seconds
Attempt 4: 8 seconds
```

This reduces unnecessary repeated connection attempts when the backend is unavailable.

It also makes the live interface more resilient to temporary connection problems.

---

# 15. The Next.js Dashboard

The frontend is the part of VADNEX that users interact with.

It is built using Next.js 16, React 19, TypeScript, and Tailwind CSS 4.

The dashboard is divided into multiple sections.

### Overview

Provides a high-level view of network activity and capture statistics.

### Capture

Allows users to work with capture sessions and monitor capture progress.

### Traffic

Displays traffic trends and protocol-related statistics.

### Packet Explorer

Provides an interface for exploring packet metadata.

### Protocol Analytics

Helps users understand which protocols are appearing in network traffic.

### Devices

Displays discovered network devices.

### Endpoints

Provides information about network endpoints and their activity.

### Alerts

Displays detection events generated by the rule-based detection system.

### Reports

Provides a place to review network analysis information.

The frontend also uses custom SVG-based charts, with table alternatives for presenting data.

The purpose of the dashboard is to make network information easier to explore without requiring users to manually inspect every packet.

---

# 16. Setting Up VADNEX

Now let's move from architecture to implementation.

The following instructions describe the development setup.

## 16.1 Prerequisites

Before building VADNEX, make sure the following tools are available:

| Requirement | Version / Notes |
|---|---|
| Operating System | Windows 10/11 or Linux |
| Python | 3.11+ |
| Node.js | 22 LTS |
| C++ Compiler | C++20 compatible |
| CMake | 3.24+ |
| Git | Latest stable version |
| Npcap | Windows live capture |
| libpcap | Linux live capture |

Node.js, Python, and the C++ build toolchain must be installed before running the corresponding setup scripts.

## 16.2 Clone the Repository

Open your terminal:

```bash
git clone https://github.com/md-owais9956/VADNEX.git
cd VADNEX
```

This downloads the project and moves you into its root directory.

## 16.3 Windows Setup

For Windows, VADNEX provides PowerShell scripts to simplify toolchain setup and development.

First, bootstrap the toolchain:

```powershell
.\scripts\bootstrap-toolchain.ps1
```

Build the C++ engine:

```powershell
.\scripts\build-engine.ps1
```

For the Windows Zig release preset:

```powershell
.\scripts\build-engine.ps1 -Preset windows-zig-release
```

Set up the application dependencies:

```powershell
.\scripts\setup.ps1
```

Start the backend:

```powershell
.\scripts\dev-api.ps1
```

Open another terminal and start the frontend:

```powershell
.\scripts\dev-web.ps1
```

Once the services are running, access:

| Service | URL |
|---|---|
| Frontend | http://127.0.0.1:3000 |
| Backend | http://127.0.0.1:8000 |
| API Documentation | http://127.0.0.1:8000/docs |

### Windows Live Capture

Windows live capture requires Npcap.

Download it from:

https://npcap.com/#download

During installation, pay attention to the option:

`Restrict Npcap driver's access to Administrators only`

If you want to capture traffic as a normal user, do not enable this restriction.

**Important:** Windows Npcap live capture has not yet been tested in the project environment. Offline capture analysis and the documented build workflow are separate from this unverified live-capture path.

## 16.4 Linux Setup

On Ubuntu or a Debian-based distribution, install the required packages:

```bash
sudo apt update

sudo apt install -y \
    build-essential \
    cmake \
    ninja-build \
    git \
    python3 \
    python3-venv \
    libpcap0.8
```

Install Node.js 22 LTS separately.

Navigate to the engine directory:

```bash
cd engine
```

Configure the Linux build:

```bash
cmake --preset linux
```

Compile the engine:

```bash
cmake --build --preset linux
```

Run the C++ tests:

```bash
ctest --preset linux
```

### Configure Live Capture Permissions

On Linux, live packet capture may require additional privileges.

Instead of running the entire application as root, the engine can be granted the required capabilities:

```bash
sudo setcap cap_net_raw,cap_net_admin=eip \
    engine/build/linux/netscope-engine
```

The executable path should match the actual build output in your environment.

Avoid running the complete application as root just to enable packet capture.

For additional Linux-specific setup details, refer to:

`docs/linux-setup.md`

---

# 17. Testing VADNEX

A network monitoring application must be reliable.

Packet parsers need to handle malformed data, backend services need to process events correctly, and the frontend needs to display information without breaking.

VADNEX uses different testing tools for different components.

| Component | Testing Tool |
|---|---|
| C++ Engine | doctest / CTest |
| Python Backend | pytest |
| Frontend | Vitest |
| TypeScript | Type checking |
| Python Code Quality | Ruff |

On Windows, the project provides a combined test script:

```powershell
.\scripts\test-all.ps1
```

### Address Sanitizer

The C++ engine also has an Address Sanitizer build configuration.

For Linux:

```bash
cmake --preset linux-asan

cmake --build --preset linux-asan

ctest --preset linux-asan
```

Address Sanitizer helps identify memory-related problems such as:

- Out-of-bounds memory access.
- Use-after-free.
- Invalid memory access.
- Certain memory corruption issues.

This is particularly useful for a packet parser because network input can contain unpredictable and malformed data.

---

# 18. Performance Benchmarks

Performance matters when working with network packets.

A packet engine should process data efficiently without making the entire application unusable.

The project includes benchmarks performed on the following system:

| Component | Configuration |
|---|---|
| Processor | Intel Core i5-12500H |
| RAM | 16 GB |
| Operating System | Windows 11 |
| Compiler | Optimized Clang 22 |

### Recorded Results

| Benchmark | Result |
|---|---:|
| Parse + Aggregate | 2.8–3.5 million packets/second |
| 1M packet file, statistics only | ~0.36 seconds |
| 1M packet file, 200 summaries/second | ~0.52 seconds |
| 1M packet file, 2,000 summaries/second | ~1.60 seconds |
| Full API import with 1M packet records stored | ~70 seconds |

These results demonstrate the difference between processing packets inside the engine and importing large amounts of packet metadata into the complete application.

The C++ engine can process packets quickly, but storing large numbers of records introduces additional database and backend overhead.

**A note about benchmarks:** These are machine-specific measurements, not universal performance guarantees. Live capture throughput has not been benchmarked, so the file-processing numbers should not be interpreted as a live-network throughput claim.

For the detailed benchmark information, refer to:

`docs/benchmarks.md`

---

# 19. Security and Privacy Considerations

Network monitoring tools must be developed responsibly.

VADNEX focuses on packet metadata rather than storing complete application payloads.

Some of its security and privacy considerations include:

- No complete packet payload storage.
- No TLS decryption.
- Passive device discovery.
- Localhost binding by default.
- Input validation through backend schemas.
- WebSocket origin and message limits.
- Configurable data retention.

The documented retention defaults are:

| Data | Retention |
|---|---|
| Packet Metadata | 24 hours |
| Sessions and Statistics | 30 days |

However, there are important limitations.

**VADNEX does not currently provide authentication.**

Therefore, the application should not be exposed to an untrusted network without additional security controls.

Also, passive device discovery can only identify devices whose traffic is visible to the capture interface.

VADNEX should only be used on networks and systems that you own or are explicitly authorized to monitor.

---

# 20. Challenges and Engineering Decisions

Building VADNEX involved more than connecting a packet capture library to a dashboard.

Several engineering decisions shaped the architecture.

### 1. Keeping Packet Processing Independent

The C++ engine and Python backend have different responsibilities.

Keeping them separate makes it easier to test, maintain, and improve each component.

### 2. Handling Untrusted Packet Data

Packet parsing requires careful bounds checking.

A malformed packet should not be able to crash the entire engine.

### 3. Managing High Traffic Rates

Sending every packet directly to the frontend would be inefficient.

Aggregation, sampling, batching, and backpressure help control the amount of information flowing through the application.

### 4. Keeping the Dashboard Real-Time

WebSockets allow the frontend to receive updates without repeatedly requesting the same information.

### 5. Making Detection Explainable

The detection system uses defined rules and thresholds.

This makes alerts easier to understand and debug, even though it cannot identify every possible suspicious behaviour.

### 6. Separating Platform-Specific Capture

Windows and Linux use different capture libraries.

The capture abstraction and dynamic library loading help keep the main processing pipeline independent of those platform-specific details.

---

# 21. Current Limitations and Future Improvements

VADNEX is an evolving project, and there are areas that can be improved.

Some current limitations include:

- Windows Npcap live capture remains untested.
- Authentication is not implemented.
- Passive discovery is limited to visible network traffic.
- Encrypted traffic is classified using available metadata rather than decrypted content.
- Packet summaries are sampled, even though aggregate statistics account for all processed packets.
- SQLite is the tested database backend.
- Live capture throughput has not yet been benchmarked.

Possible future improvements include:

- Authentication and role-based access control.
- More advanced detection rules.
- Additional protocol decoders.
- Improved device identification.
- More database backend options.
- Better historical traffic analysis.
- Expanded reporting capabilities.
- More extensive cross-platform live-capture testing.
- Performance benchmarking under sustained live traffic.

The long-term objective is to make VADNEX a more capable platform for understanding and investigating network behaviour.

---

# 22. What I Learned from Building VADNEX

Working on VADNEX brought together several areas of computer science and software engineering.

It provided practical experience with:

- C++ and low-level byte manipulation.
- Network protocols and packet structures.
- TCP/IP fundamentals.
- PCAP and PCAPNG file formats.
- Multithreading and concurrency.
- Ring buffers and backpressure.
- Inter-process communication.
- Python and FastAPI.
- Database design and batch operations.
- WebSockets and real-time applications.
- React, Next.js, and TypeScript.
- Testing, debugging, and performance analysis.
- Cross-platform development.

One of the biggest takeaways was understanding how different components of a system interact.

A packet parser may work perfectly in isolation, but that is only one part of the complete application.

The engine, backend, database, and frontend must all communicate correctly for the system to work as intended.

That is what makes building a complete system interesting.

---

# 23. Final Thoughts

VADNEX started with a simple idea: understand what is happening inside a network.

But implementing that idea required working across multiple layers of software engineering, from parsing raw packet bytes in C++ to displaying meaningful information through a real-time web dashboard.

It combines low-level systems programming, networking, backend engineering, database management, and frontend development into one project.

There is still plenty of room to improve, and that is part of the journey.

Because understanding a network is one thing.

Building a system that can explore it is another.

**Welcome to VADNEX — Vader's Network Explorer.**

---

## Explore the Project

**GitHub Repository:**  
https://github.com/md-owais9956/VADNEX

Explore the source code, architecture documentation, setup guides, and implementation details in the repository.

*Built with C++20, Python, FastAPI, Next.js, React, TypeScript, and a considerable amount of curiosity about what happens behind every network connection.*
