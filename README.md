# Basic Network Sniffer

## Project overview
This is a small beginner Python project that uses Scapy to capture IP packets and display basic packet metadata.

## Information displayed
- Timestamp
- Protocol (TCP, UDP, ICMP or Other)
- Source and destination IP addresses
- Source and destination ports when available

The script does not display or save packet payloads.

## Requirements
- Python 3
- Scapy (`pip install -r requirements.txt`)
- Packet-capture permissions on the computer

## Run
```bash
python -m pip install -r requirements.txt
python sniffer.py
```

Depending on the operating system, administrator/root privileges and a packet-capture driver may be required.

## Responsible use
Only capture traffic on your own device or a network for which you have explicit permission. Do not use this project to inspect other people's traffic. Test it in an authorised lab and add your own genuine screenshots and observations.
