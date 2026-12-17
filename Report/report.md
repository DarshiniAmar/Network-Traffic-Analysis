
# Network Traffic Capture and Protocol Analysis

## 1. Objective

To capture network traffic using Wireshark, analyze captured packets, identify different network protocols, examine packet details, and save the captured traffic in PCAP format.

## 2. Tools Used

- **Wireshark** – Network packet capture and analysis.
- **Windows 11** – Operating system.
- **Google Chrome** – To generate network traffic.
- **Command Prompt** – To generate traffic using the ping command.

## 3. Procedure

### Step 1: Open Wireshark

Opened Wireshark and viewed the available network interfaces.

### Step 2: Select Network Interface

Selected the active network interface to monitor network communication.

### Step 3: Start Packet Capture

Started capturing network packets on the selected interface.

### Step 4: Generate Network Traffic

Generated network traffic by visiting websites using Google Chrome and executing the following command in Command Prompt:

```cmd
ping google.com
```

Captured network traffic for approximately one minute.

### Step 5: Stop Packet Capture

Stopped the capture after collecting network packets. The captured packets were displayed in the Wireshark packet list.

### Step 6: Apply Protocol Filters

Applied the following display filters to identify different protocols:

| Protocol | Filter | Purpose |
|---|---|---|
| DNS | `dns` | Displays domain name lookup packets. |
| TCP | `tcp` | Displays TCP communication packets. |
| ICMP | `icmp` | Displays network diagnostic packets. |

### Step 7: Analyze Packet Details

Selected individual packets and examined the following information:

- Frame number and packet length.
- Source and destination MAC addresses.
- Source and destination IP addresses.
- Source and destination port numbers.
- Protocol information.

### Step 8: Export Packet Capture

Saved the captured network traffic in PCAP format using **File → Save As**.

The exported file is named:

`network-traffic.pcap`

## 4. Protocol Analysis

### DNS (Domain Name System)

- Translates domain names into IP addresses.
- Helps devices locate websites and network services.

### TCP (Transmission Control Protocol)

- Provides reliable communication between devices.
- Ensures data is delivered in the correct order.

### ICMP (Internet Control Message Protocol)

- Used for network diagnostics and error reporting.
- Commonly used by the ping command to test connectivity.

## 5. Observations and Findings

- Successfully captured network traffic using Wireshark.
- Generated traffic through website browsing and the ping command.
- Applied DNS, TCP, and ICMP display filters.
- Identified different protocols in the captured packets.
- Examined packet headers and communication details.
- Exported the captured traffic as a PCAP file.

## 6. Project Structure

```text
Packets report/
└── network-traffic.pcap

Report/
├── network-traffic.pcap
└── report.md

Screenshots/
├── 01-Wireshark.png
├── 02-packets capture.png
├── 03-dns packets.png
├── 04-tcp packets.png
├── 05-icmp packets.png
└── 06-specific packet analysis.png
```

## 7. Conclusion

Successfully performed network traffic capture and protocol analysis using Wireshark. Captured packets, applied protocol filters, identified different network protocols, examined packet details, and exported the captured traffic in PCAP format.

This task provided practical knowledge of network communication, packet inspection, and protocol analysis.
