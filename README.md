Author: B Bharath Kishore
Packet Sniffer – Python Network Monitoring Tool
Developed by B Bharath Kishore

A professional-grade Network Packet Sniffer designed using Python & Scapy to help students, cybersecurity beginners, and network analysts capture and analyze packets efficiently.
This tool aims to simplify real-world packet inspection while providing flexibility through command-line arguments.

📚 Table of Contents

Overview

Features

Requirements

Installation

Usage

CLI Options

Output

Project Structure

Future Enhancements

Author

📘 Overview

Packet sniffing is a fundamental part of network forensics, penetration testing, vulnerability assessment, and real-time traffic monitoring.
This tool captures packets directly from the network interface and allows:

✔ Protocol filtering
✔ Reading from .pcap
✔ Saving sniffed traffic
✔ Summaries and debugging
✔ Lightweight terminal usage

Built as a practical learning tool for network security and Cybersecurity labs.

✨ Features
🔹 Real-Time Packet Capture

Sniffs packets from any network interface with Scapy.

🔹 Protocol Filtering

Supports filtering:

tcp

udp

icmp

🔹 PCAP Reading

Load .pcap files and view packet summaries.

🔹 Save Captured Packets

Automatically stores capture results inside /output.

🔹 Command-Line Arguments

User-friendly with argparse:

--capture     (number of packets)
--filter      (protocol)
--read        (pcap path)
--save        (store results)

🛠 Requirements

Python 3.8+

Scapy library

Linux / Parrot OS / Kali / Windows (with admin privileges)

Root permissions for live capture

⚙️ Installation
1️⃣ Clone the Repository
git clone https://github.com/yourusername/packet-sniffer.git
cd packet-sniffer

2️⃣ Install Dependencies
pip install scapy

🚀 Usage
✔ Capture Live Packets
sudo python main.py --capture 20

✔ Capture Only TCP Packets
sudo python main.py --capture 20 --filter tcp

✔ Read Packets from File
python main.py --read traffic.pcap

✔ Save Capture to File
sudo python main.py --capture 30 --save

🔧 CLI Options
Option	Description	Example
--capture	Number of packets to capture	--capture 10
--filter	Apply protocol filter	--filter udp
--read	Load .pcap file	--read sample.pcap
--save	Save captured packets	--save
📁 Output

Saved files are stored in:

output/packet_capture.pcap


This .pcap can be analyzed using:

Wireshark

Tshark

Scapy scripts

📂 Project Structure
packet-sniffer/
│── main.py
│── README.md
│── output/
│     └── packet_capture.pcap

🚀 Future Enhancements

GUI-based packet viewer

Colored terminal output

Live packet statistics

Export to JSON / CSV

Apply BPF-level filters

👤 Author
B Bharath Kishore

Cybersecurity Enthusiast | Python Developer | SIH Participant
