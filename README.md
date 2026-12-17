
# Network Traffic Capture and Protocol Analysis

## Project Overview

This project focuses on capturing and analyzing network traffic using **Wireshark**. Packets were captured, filtered based on different protocols, and examined to understand network communication.

## Objective

To capture network packets, identify different protocols, analyze packet details, and export the captured traffic in PCAP format.

## Tools Used

- Wireshark
- Windows 11
- Google Chrome
- Command Prompt

## Tasks Performed

1. Opened Wireshark and selected the active network interface.
2. Started capturing network packets.
3. Generated traffic by browsing websites and using the ping command.
4. Captured network traffic for approximately one minute.
5. Stopped the packet capture.
6. Applied protocol filters to identify different protocols.
7. Examined packet details, including IP addresses and port numbers.
8. Exported the captured traffic as a `.pcap` file.

## Protocols Analyzed

| Protocol | Display Filter | Description |
|---|---|---|
| DNS | `dns` | Resolves domain names into IP addresses. |
| TCP | `tcp` | Provides reliable communication between devices. |
| ICMP | `icmp` | Used for network diagnostics and connectivity testing. |

## Project Structure

| Folder / File | Description |
|---|---|
| `README.md` | Main project overview and documentation. |
| `network-traffic.pcap` | Captured network traffic. |
| `Report/` | Contains the detailed report and PCAP file. |
| `Report/report.md` | Detailed procedure, protocol analysis, findings, and conclusion. |
| `Report/network-traffic.pcap` | Saved packet capture file. |
| `Screenshots/` | Contains screenshots of the capture and analysis process. |
| `01-Wireshark.png` | Wireshark application. |
| `02-packets capture.png` | Captured network packets. |
| `03-dns packets.png` | DNS packet filtering. |
| `04-tcp packets.png` | TCP packet filtering. |
| `05-icmp packets.png` | ICMP packet filtering. |
| `06-specific packet analysis.png` | Detailed packet inspection. |

## Screenshots

The screenshots provide evidence of:

- Wireshark installation and interface.
- Network packet capture.
- DNS, TCP, and ICMP protocol filtering.
- Individual packet analysis.

## Output

The captured network traffic was exported in PCAP format.

**Output File:** `network-traffic.pcap`

## Detailed Report

Refer to [report.md](Report/report.md) for the complete procedure, protocol analysis, observations, and conclusion.

## Conclusion

Successfully performed network traffic capture and protocol analysis using Wireshark. Identified different network protocols, examined packet details, and exported the captured traffic in PCAP format. This task provided practical knowledge of network communication and packet analysis.
