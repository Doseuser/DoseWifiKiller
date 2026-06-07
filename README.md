```markdown
# WiFi Deauthenticator

Python tool for sending deauthentication frames on WiFi networks. It uses `scapy` and requires a monitor mode interface.

## Requirements

- Python 3.6 or higher
- `scapy`
- `wireless-tools` (iwconfig)
- Superuser privileges (root)

## Installation

Clone the repository and install the dependency:

```bash
git clone https://github.com/user/wifi-deauthenticator.git
cd wifi-deauthenticator
pip install scapy
```

If `iwconfig` is not installed:

```bash
# Debian / Ubuntu
sudo apt install wireless-tools
```

## Usage

```bash
sudo python3 deauth.py -i <interface> -b <BSSID> [options]
```

### Options

| Argument        | Description |
|-----------------|-------------|
| `-i`, `--interface` | Monitor mode interface (e.g. `wlan0mon`) |
| `-b`, `--bssid`     | Target access point MAC address |
| `-c`, `--client`    | Client MAC (default: `ff:ff:ff:ff:ff:ff` — broadcast) |
| `-n`, `--count`     | Number of packets to send (0 = infinite, default 0) |
| `-t`, `--interval`  | Interval between packets in seconds (default 0.1) |
| `--channel`         | Set the specified channel before attacking |

### Examples

Continuously deauthenticate all clients from an AP:

```bash
sudo python3 deauth.py -i wlan0mon -b AA:BB:CC:DD:EE:FF
```

Deauthenticate a specific client with 100 packets:

```bash
sudo python3 deauth.py -i wlan0mon -b AA:BB:CC:DD:EE:FF -c 11:22:33:44:55:66 -n 100
```

Send packets on channel 6:

```bash
sudo python3 deauth.py -i wlan0mon -b AA:BB:CC:DD:EE:FF --channel 6
```


MIT
```
