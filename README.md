# ArpSpr — ARP Spoofing Tool

A simple ARP spoofing script written in Python using [Scapy](https://scapy.net/).
It performs a Man-in-the-Middle (MITM) attack by poisoning the ARP cache of both
the target and the gateway, then restores the network state on exit.

> ⚠️ **Disclaimer:** This tool is provided for **educational and authorized
> security testing purposes only**. Using it on networks you do not own or have
> explicit permission to test is illegal. The author is not responsible for any
> misuse or damage caused by this tool.

## Features

- ARP cache poisoning between a target host and the gateway.
- Automatic MAC address resolution via ARP requests.
- Continuous spoofing loop (every 2 seconds).
- Automatic network restoration on `Ctrl+C` (sends correct ARP replies).
- Simple CLI interface using `argparse`.

## Requirements

- Python 3.x
- [Scapy](https://scapy.net/) (`pip install scapy`)
- Root / administrative privileges (required for raw packet sending)
- Linux (recommended) — works on any OS with Scapy support and raw socket access

## Installation

```bash
git clone https://github.com/SifuProject/arp-spoof.git
cd arp-spoof
pip install scapy
sudo chmod +x arp-spoof 
```
## Usage
```bash
sudo ./arp-spoof <TargetIP> <GatewayIP>
```

## Example
```bash
sudo python3 arp-spoof.py 192.168.1.10 192.168.1.1
```
**Output**:
```text
[*] Attacking..
[*] ARP Spoof packets sent
[*] ARP Spoof packets sent
...
^C
[!] Restoring...
[+] Done.
```

## How It Works
Resolves the MAC addresses of both the target and the gateway using ARP requests.

Repeatedly sends forged ARP replies to the target (claiming the gateway's IP is at
the attacker's MAC) and to the gateway (claiming the target's IP is at the
attacker's MAC).

On interruption (Ctrl+C), sends correct ARP replies to restore the original
mappings.

## Legal Notice

This project is intended for educational purposes and authorized penetration
testing only. You must have explicit permission to test any network or device.
Unauthorized use may violate local and international laws.
