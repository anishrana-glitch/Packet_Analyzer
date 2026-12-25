<div align="center">

# 🛡️ Packet Analyzer
### A Multi-Threaded Deep Packet Inspection Engine in C++

[![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)](https://en.cppreference.com/w/cpp/17)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-2563EB?style=for-the-badge)](#-getting-started)
[![Architecture](https://img.shields.io/badge/Architecture-Multi--Threaded-0891B2?style=for-the-badge)](#-processing-architecture)
[![Domain](https://img.shields.io/badge/Domain-Network%20Security-7C3AED?style=for-the-badge)](#-key-capabilities)

**Inspect. Classify. Filter. Understand network traffic.**

A C++17-based DPI engine that reads PCAP captures, parses network protocols, identifies applications using HTTP Host and TLS SNI metadata, applies configurable blocking rules, and writes permitted packets to a filtered PCAP file.

[🚀 Getting Started](#-getting-started) · [⚙️ How It Works](#-how-it-works) · [🧵 Architecture](#-processing-architecture) · [💻 Usage](#-usage)

</div>

---

## 🔍 Overview

**Packet Analyzer** is a Deep Packet Inspection (DPI) project designed to explore how network traffic can be inspected and classified beyond basic packet-header information.

It processes packet capture (`.pcap`) files and performs a sequence of operations:

- Reads packets from a PCAP file.
- Parses Ethernet, IPv4, TCP and UDP protocol information.
- Tracks connections using a network five-tuple.
- Extracts domain metadata from HTTP Host headers and TLS Server Name Indication (SNI), when present.
- Classifies recognizable application traffic.
- Applies IP, application and domain blocking rules.
- Writes permitted packets into a new PCAP file.
- Produces packet, protocol, application and thread-processing statistics.

> **Important:** This is an offline PCAP-processing engine. It does not decrypt HTTPS payloads. TLS SNI is metadata in the ClientHello when it is visible; encrypted client hello (ECH), fragmented handshakes, unsupported protocols and incomplete captures can limit domain identification.

## ✨ Key Capabilities

<table>
<tr>
<td width="50%" valign="top">

### 📦 PCAP Processing
Read packet captures from tools such as Wireshark and process packets sequentially or through the multi-threaded pipeline.

### 🧩 Protocol Parsing
Extract Ethernet, IPv4, TCP and UDP information, including addresses, ports and protocol metadata.

### 🌐 Domain Identification
Inspect HTTP Host metadata and TLS ClientHello SNI to identify supported domains.

</td>
<td width="50%" valign="top">

### 🧠 Application Classification
Map recognized domain names to application categories such as YouTube, Facebook, Google and other supported signatures.

### 🚫 Rule-Based Filtering
Filter traffic using source IP, application and domain matching rules.

### 📊 Processing Reports
Review packet totals, forwarded and dropped traffic, protocol breakdowns, application statistics and worker-thread activity.

</td>
</tr>
</table>

## 🔄 How It Works

The engine follows this high-level processing pipeline:

```mermaid
flowchart TD
    A["📁 Input PCAP File"] --> B["📥 PCAP Reader"]
    B --> C["🔎 Packet Parser"]
    C --> D["🧬 Extract Ethernet / IPv4 / TCP / UDP"]
    D --> E["🔗 Five-Tuple Flow Tracking"]
    E --> F["🌐 HTTP Host / TLS SNI Inspection"]
    F --> G["🧠 Application Classification"]
    G --> H{"🚦 Blocking Rules"}
    H -->|"Blocked"| I["🚫 Drop Packet"]
    H -->|"Allowed"| J["📤 Write to Output PCAP"]
    I --> K["📊 Processing Statistics"]
    J --> K
```

### Processing stages

| Stage | Component | Responsibility |
|---|---|---|
| 01 | PCAP Reader | Opens the capture and reads packet records |
| 02 | Packet Parser | Extracts link, network and transport-layer fields |
| 03 | Flow Tracker | Groups packets using the five-tuple |
| 04 | SNI / Host Extractor | Attempts to identify domain metadata |
| 05 | Application Classifier | Maps recognized domains to application types |
| 06 | Rule Manager | Evaluates configured IP, app and domain rules |
| 07 | Output Writer | Writes allowed packets to the output capture |
| 08 | Statistics | Summarizes processing and classification results |

## 🧵 Processing Architecture

The repository contains two processing approaches:

### 1. Single-threaded implementation

A straightforward processing path suitable for understanding the packet-processing lifecycle and working with smaller captures.

```mermaid
flowchart LR
    A["PCAP Input"] --> B["Reader"]
    B --> C["Parser"]
    C --> D["Flow + DPI"]
    D --> E{"Rules"}
    E -->|"Allow"| F["Output PCAP"]
    E -->|"Block"| G["Drop"]
```

### 2. Multi-threaded implementation

The multi-threaded engine distributes packet processing across Load Balancer and Fast Path workers.

```mermaid
flowchart TD
    A["📥 Reader Thread"] --> B1["⚖️ Load Balancer 0"]
    A --> B2["⚖️ Load Balancer 1"]
    B1 --> C1["⚡ Fast Path Workers"]
    B2 --> C2["⚡ Fast Path Workers"]
    C1 --> D["📤 Output Queue"]
    C2 --> D
    D --> E["📝 Output Writer Thread"]
    E --> F["📁 Filtered PCAP"]
```

**Why the five-tuple matters:** Packets belonging to the same connection can be directed consistently to the same processing worker using a hash of the connection's source IP, destination IP, source port, destination port and protocol. This helps preserve per-flow state during inspection.

The implementation uses thread-safe queues and synchronization primitives to coordinate producer and consumer threads.

## 🧠 Deep Packet Inspection

### What information is inspected?

| Layer / Protocol | Information |
|---|---|
| Ethernet | Source MAC, destination MAC and EtherType |
| IPv4 | Source IP, destination IP, TTL and protocol |
| TCP | Source port, destination port, flags and other header fields |
| UDP | Source port and destination port |
| HTTP | Host header, when available |
| TLS | SNI hostname in a visible ClientHello |

### TLS SNI extraction

During a TLS handshake, a ClientHello may contain a Server Name Indication extension. The engine inspects this metadata to obtain a hostname when it is available in the captured packet data.

```mermaid
sequenceDiagram
    participant C as Client
    participant E as DPI Engine
    participant S as Server
    C->>E: TLS ClientHello
    Note over E: Inspect visible handshake metadata
    E->>E: Locate SNI extension
    E->>E: Extract hostname (if present)
    E->>E: Classify and evaluate rules
    E->>S: Allowed traffic continues in output
```

This is metadata inspection, not TLS decryption. The engine does not recover encrypted application content.

## 🚫 Traffic Filtering

The documented command-line interface supports three rule categories:

| Rule | Example | Purpose |
|---|---|---|
| IP | `--block-ip 192.168.1.50` | Block traffic matching a source IP |
| Application | `--block-app YouTube` | Block a recognized application category |
| Domain | `--block-domain facebook` | Block a domain/SNI substring match |

When a flow is identified as blocked, subsequent packets belonging to that flow can be dropped according to the engine's flow-tracking logic.

## 📊 Reporting

The engine prints a processing report containing information such as:

- Total packets and bytes processed.
- TCP and UDP packet counts.
- Forwarded and dropped packet counts.
- Load Balancer dispatch statistics.
- Fast Path worker statistics.
- Application classification breakdown.
- Detected domain/SNI entries.

The exact values depend on the input capture and active filtering rules.

## 🧰 Technology Stack

<div align="center">

| Technology | Role |
|---|---|
| **C++17** | Core implementation |
| **STL** | Data structures and utilities |
| **Threads** | Parallel packet processing |
| **Mutex / Condition Variable** | Thread synchronization |
| **PCAP** | Packet capture input and output |
| **Python 3** | Test PCAP generation |
| **CMake / GCC / MSVC** | Build tooling |

</div>

## 📁 Project Structure

```text
Packet_Analyzer/
│
├── include/                    # Header files and declarations
│   ├── pcap_reader.h           # PCAP file reading
│   ├── packet_parser.h         # Network protocol parsing
│   ├── sni_extractor.h         # HTTP Host / TLS SNI extraction
│   ├── types.h                 # Core data structures and types
│   ├── rule_manager.h          # Blocking rules
│   ├── connection_tracker.h    # Connection / flow tracking
│   ├── load_balancer.h         # Load-balancer worker
│   ├── fast_path.h             # Packet-processing worker
│   ├── thread_safe_queue.h     # Thread-safe queue
│   └── dpi_engine.h            # DPI orchestration
│
├── src/                        # C++ implementation
│   ├── pcap_reader.cpp
│   ├── packet_parser.cpp
│   ├── sni_extractor.cpp
│   ├── types.cpp
│   ├── main_working.cpp        # Single-threaded entry point
│   └── dpi_mt.cpp              # Multi-threaded entry point
│
├── dpi_engine/                 # DPI-related project resources
├── generate_test_pcap.py       # Generate sample packet captures
├── test_dpi.pcap               # Sample test capture
├── output.pcap                 # Example output capture
├── CMakeLists.txt
├── WINDOWS_SETUP.md            # Windows build guide
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- A C++17-compatible compiler (GCC, Clang or MSVC).
- Python 3 if you want to generate the sample PCAP.
- A terminal or IDE such as Visual Studio or VS Code.

The project documentation describes a build path without additional third-party libraries for the core engine.

### 1. Clone the repository

```bash
git clone https://github.com/anishrana-glitch/Packet_Analyzer.git
cd Packet_Analyzer
```

### 2. Build the multi-threaded engine

**Linux / macOS / WSL (GCC):**

```bash
g++ -std=c++17 -pthread -O2 -I include -o dpi_engine \
    src/dpi_mt.cpp \
    src/pcap_reader.cpp \
    src/packet_parser.cpp \
    src/sni_extractor.cpp \
    src/types.cpp
```

**Windows (MinGW-w64):**

```bash
g++ -std=c++17 -O2 -I include -o dpi_engine.exe ^
    src/dpi_mt.cpp ^
    src/pcap_reader.cpp ^
    src/packet_parser.cpp ^
    src/sni_extractor.cpp ^
    src/types.cpp
```

For MSVC, use the Visual Studio Developer Command Prompt and the build instructions in [`WINDOWS_SETUP.md`](WINDOWS_SETUP.md).

### 3. Generate sample traffic (optional)

```bash
python generate_test_pcap.py
```

This generates the sample `test_dpi.pcap` capture.

### 4. Run the engine

**Linux / macOS / WSL:**

```bash
./dpi_engine test_dpi.pcap output.pcap
```

**Windows:**

```powershell
.\dpi_engine.exe test_dpi.pcap output.pcap
```

## 💻 Usage

### Basic processing

```bash
./dpi_engine input.pcap output.pcap
```

### Apply blocking rules

```bash
./dpi_engine input.pcap output.pcap \
    --block-app YouTube \
    --block-app TikTok \
    --block-ip 192.168.1.50 \
    --block-domain facebook
```

### Configure worker counts

```bash
./dpi_engine input.pcap output.pcap --lbs 4 --fps 4
```

This requests 4 Load Balancer workers and 4 Fast Path workers per Load Balancer, according to the documented CLI configuration.

> **Note:** Use the executable name and path appropriate to your operating system. The Windows-specific setup guide includes additional compiler and troubleshooting instructions.

## 🧪 Testing

A sample PCAP generator is included:

```bash
python generate_test_pcap.py
```

You can also use packet captures saved from [Wireshark](https://www.wireshark.org/). Save captures in a supported PCAP format, then pass the file path to the engine.

Use only packet captures you own or are authorized to inspect. Be mindful that packet captures may contain sensitive network metadata.

## ⚠️ Scope and Limitations

- The current workflow is based on offline PCAP files; it is not presented as a live network capture agent.
- The engine does not decrypt TLS traffic.
- SNI-based identification depends on the hostname being visible in the captured ClientHello. ECH and other privacy mechanisms can hide it.
- Domain and application classification depends on the signatures implemented in the project.
- Incomplete, fragmented or unsupported packet formats may not provide enough information for classification.
- The output PCAP contains packets that pass the engine's filtering logic; this is not the same as configuring an operating-system firewall or blocking traffic on a live network interface.

## 🛣️ Possible Future Enhancements

Potential directions for extending the project:

- Expanded application signatures and protocol support.
- Improved handling of fragmented TLS handshakes.
- QUIC / HTTP/3 traffic identification.
- Persistent rule configuration.
- Live traffic capture integration.
- Real-time monitoring dashboard and visualization.
- Performance benchmarking across worker configurations.

These are ideas for future development, not claims about current functionality.

## 🎯 What This Project Demonstrates

- Practical understanding of Ethernet, IPv4, TCP and UDP packet structures.
- Binary file parsing and PCAP record handling.
- Flow identification using the five-tuple.
- HTTP and TLS metadata inspection.
- Rule-based traffic filtering.
- Multi-threaded programming and producer-consumer architecture.
- Synchronization with mutexes and condition variables.
- Command-line tooling and processing reports.

## 🤝 Contributing

Contributions, suggestions and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Test with suitable PCAP files.
5. Open a pull request describing the change.

## 👨‍💻 Author

**Anish Rana**

[![GitHub](https://img.shields.io/badge/GitHub-anishrana--glitch-181717?style=for-the-badge&logo=github)](https://github.com/anishrana-glitch)

---

<div align="center">

### ⚡ Turning raw packets into network intelligence.

**If you find this project interesting, consider giving the repository a ⭐**

[⬆ Back to top](#-packet-analyzer)

</div>
