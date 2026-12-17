
# Network Traffic Capture and Protocol Analysis

## 1. Objective

To capture network traffic using Wireshark, analyze the captured packets, identify different network protocols, examine packet details, and export the capture as a `.pcap` file.

## 2. Tools Used

- **Wireshark** – Network packet capture and analysis.
- **Windows 11** – Operating system.
- **Google Chrome** – To generate network traffic.
- **Command Prompt** – To generate traffic using the ping command.

## 3. Procedure

### Step 1: Open Wireshark

Opened the installed Wireshark application and viewed the available network interfaces.

### Step 2: Select Network Interface

Selected the active network interface (Wi-Fi or Ethernet) to monitor network communication.

### Step 3: Start Packet Capture

Started capturing packets on the selected network interface.

### Step 4: Generate Network Traffic

Generated network traffic by:

- Visiting websites using Google Chrome.
- Executing the following command in Command Prompt:

```cmd
ping google.com
```

Allowed Wireshark to capture network traffic for approximately one minute.

### Step 5: Stop Packet Capture

Stopped the capture after collecting network packets. The captured packets were displayed in the Wireshark packet list.

### Step 6: Apply Protocol Filters

Used Wireshark display filters to identify and analyze different protocols.

The following filters were tested:

| Protocol | Display Filter | Purpose |
|---|---|---|
| DNS | `dns` | Displays domain name lookup packets. |
| TCP | `tcp` | Displays TCP communication packets. |
| ICMP | `icmp` | Displays network diagnostic packets. |

### Step 7: Examine Packet Details

Selected individual packets and examined the available packet information.

The following details were observed:

- Frame number and packet length.
- Source and destination MAC addresses.
- Source and destination IP addresses.
- Source and destination port numbers.
- Protocol information.

### Step 8: Export Packet Capture

Saved the captured network traffic using the **File → Save As** option.

Exported the capture in PCAP format with the filename:

`network-traffic.pcap`

## 4. Protocol Analysis

### DNS (Domain Name System)

- Used to translate domain names into IP addresses.
- Helps devices locate websites and other network services.

### TCP (Transmission Control Protocol)

- Provides reliable communication between devices.
- Helps ensure data is delivered correctly.

### ICMP (Internet Control Message Protocol)

- Used for network diagnostics and error reporting.
- Commonly used by the ping command to test network connectivity.

**Note:** Include only the protocols that were actually present in your capture.

## 5. Observations and Findings

- Successfully captured network packets using Wireshark.
- Generated network traffic through website browsing and the ping command.
- Applied protocol-based display filters.
- Identified different network protocols in the captured traffic.
- Examined packet headers and communication details.
- Exported the captured traffic into a `.pcap` file.

## 6. Project Files

| File / Folder | Description |
|---|---|
| `REPORT.md` | Project documentation and findings. |
| `network-traffic.pcap` | Captured network traffic. |
| `screenshots/` | Screenshots of the capture and analysis process. |

## 7. Conclusion

Successfully performed network traffic capture and protocol analysis using Wireshark. Captured packets, applied protocol filters, examined packet details, and exported the captured traffic in PCAP format. This task provided practical knowledge of network communication and packet analysis.
