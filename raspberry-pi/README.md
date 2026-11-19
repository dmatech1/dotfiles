# General Settings

This can be [done automatically](https://www.raspberrypi.com/documentation/computers/configuration.html#the-raspi-config-command-line-interface)
or [interactively](https://www.raspberrypi.com/documentation/computers/configuration.html#the-raspi-config-tool) with `raspi-config`.

```bash
# 3 Interface Options       Configure connections to peripherals
# P2 SSH                    Enable/disable remote command line access using SSH

# 1 System Options          Configure system settings
# S1 Wireless LAN           Enter SSID and passphrase

# 1 System Options          Configure system settings
# S7 Splash Screen          Choose graphical splash screen or text boot
sudo raspi-config nonint do_boot_splash 1
```

## Log Rotation

`/etc/logrotate.conf`

```
rotate 400
create
compress
```

## Disabling "CUPS"

I can't imagine ever needing to print from one of these devices, so I disabled the
[CUPS](https://www.cups.org/) services.  I have plenty of storage, so I don't need
to completely remove them.

```bash
sudo systemctl stop cups.service cups-browsed.service cups.path cups.socket
sudo systemctl disable cups.service cups-browsed.service cups.path cups.socket
```

## Useful Packages

Raspbian doesn't include a lot of useful stuff as part of the default installation, so
I typically get a bunch of extra packages.

### Networking

| Package           | Description |
| :---------------- | :---------- |
| hping3            | Active Network Smashing Tool |
| iputils-arping    | Tool to send ICMP echo requteests to an ARP address |
| iputils-tracepath | Tools to trace the network path to a remote host |
| mtr               | Full screen ncurses and X11 traceroute tool |
| ncat              | NMAP netcat reimplementation |
| netcat-openbsd    | TCP/IP swiss army knife |
| nmap              | The Network Mapper |
| socat             | multipurpose relay for bidirectional data transfer |
| tcpdump           | command-line network traffic analyzer |
| traceroute        | Traces the route taken by packets over an IPv4/IPv6 network |
| wakeonlan         | Sends 'magic packets' to wake-on-LAN enabled ethernet adapters |

| Package           | Description |
| :---------------- | :---------- |
| pv                | Shell pipeline element to meter data passing through |
| vim               | Vi IMproved - enhanced vi editor |

```bash
sudo apt install hping3 iputils-arping iputils-tracepath mtr ncat netcat-openbsd nmap socat tcpdump traceroute wakeonlan pv vim
```

Also make sure that everything is up to date.

```bash
sudo apt update -y
sudo apt list --upgradable
sudo apt full-upgrade -y
```

# Device-Specific Configuration

## Raspberry Pi Zero W Customizations

These devices are fairly old and underpowered, so I stripped down the configuration
to free memory and speed up the bootup process.

### Disabling the GUI

It's possible to use these things with X, but they boot faster if they stay in text mode.

```bash
# 1 System Options          Configure system settings
# S5 Boot / Auto Login      Select boot into desktop or to command line
# B1 Console                Text console, requiring user to login
sudo raspi-config nonint do_boot_behaviour B1

# 4 Performance Options     Configure performance settings
# P2 GPU Memory             Change the amount of memory made available to the GPU
sudo ...
```

## Raspberry Pi Zero 2 W

At the moment, I'm having some issues connecting to a WPA2/WPA3 network with the Raspberry Pi Zero 2 W.  My temporary [workaround](https://github.com/raspberrypi/linux/issues/7634#issuecomment-5742594834) is to place the following line in both `/etc/modprobe.d/rpi-brcmfmac.conf` and `/usr/lib/modprobe.d/rpi-brcmfmac.conf`:

```
options brcmfmac roamoff=1 feature_disable=0x2282000
```

For reference, here are the features (defined in [features.h](https://github.com/torvalds/linux/blob/master/drivers/net/wireless/broadcom/brcm80211/brcmfmac/feature.h)):

| Bitmask    | Code                     | Description |
|        --: | :--                      | :-- |
| 0x00000001 | MBSS                     | Multiple BSSID support (eg. guest network in AP mode). |
| 0x00000002 | MCHAN                    | Multi-channel for concurrent P2P. |
| 0x00000004 | PNO                      | Preferred network offload. |
| 0x00000008 | WOWL                     | Wake-On-WLAN. |
| 0x00000010 | P2P                      | Peer-to-peer |
| 0x00000020 | RSDB                     | Real Simultaneous Dual Band |
| 0x00000040 | TDLS                     | Tunneled Direct Link Setup |
| 0x00000080 | SCAN_RANDOM_MAC          | Random MAC during (net detect) scheduled scan. |
| 0x00000100 | WOWL_ND                  | WOWL net detect (PNO) |
| 0x00000200 | WOWL_GTK                 | (WOWL) GTK rekeying offload |
| 0x00000400 | WOWL_ARP_ND              | ARP and Neighbor Discovery offload support during WOWL. |
| 0x00000800 | MFP                      | 802.11w Management Frame Protection. |
| 0x00001000 | GSCAN                    | Enhanced scan offload feature. |
| 0x00002000 | FWSUP                    | Firmware supplicant. |
| 0x00004000 | MONITOR                  | Firmware can pass monitor packets to host. |
| 0x00008000 | MONITOR_FLAG             | Firmware flags monitor packets. |
| 0x00010000 | MONITOR_FMT_RADIOTAP     | Firmware provides monitor packets with radiotap header |
| 0x00020000 | MONITOR_FMT_HW_RX_HDR    | Firmware provides monitor packets with hw/ucode header |
| 0x00040000 | DOT11H                   | Firmware supports 802.11h |
| 0x00080000 | SAE                      | Simultaneous authentication of equals |
| 0x00100000 | FWAUTH                   | Firmware authenticator |
| 0x00200000 | DUMP_OBSS                | Firmware has capable to dump obss info to support ACS |
| 0x00400000 | SCAN_V2                  | Version 2 scan params |
| 0x00800000 | PMKID_V2                 |  |
| 0x01000000 | PMKID_V3                 |  |
| 0x02000000 | SAE_EXT                  | SAE authentication handled by user-space supplicant |
| 0x04000000 | FBT                      |  |
| 0x08000000 | OKC                      |  |

**Sources:**
* [Zero 2 W loses Wi-Fi on WPA2/WPA3 transition AP after wpasupplicant 2:2.10-24+rpt1: SAE now advertised, rpi-brcmfmac.conf misses SAE_EXT (bit 25) · Issue #7634 · raspberrypi/linux](https://github.com/raspberrypi/linux/issues/7634)
* [brcmfmac fails to connect to WPA2/WPA3 mixed-mode AP · Issue #4976 · raspberrypi/linux](https://github.com/raspberrypi/linux/issues/4976)
* [WPA3 broken on Pi 3 with 6.6 (and works with 6.1) · Issue #6130 · raspberrypi/linux](https://github.com/raspberrypi/linux/issues/6130)
* [WPA3 SAE is not supported on Pi 400 (BCM43456) · Issue #7610 · raspberrypi/linux](https://github.com/raspberrypi/linux/issues/7610)
* [wifi: brcmfmac: firmware crash when using WPA3/SAE · Issue #7528 · raspberrypi/linux](https://github.com/raspberrypi/linux/issues/7528)

## Raspberry Pi 4

This device has enough memory to use X without issues.  But I still disable CUPS because I don't need it.

# Upgrading

Before doing anything, do something like the following to back up the most important stuff.

```bash
ssh pi@192.168.1.22 sudo tar cJv /root /etc /home/pi /var/lib/dpkg/ > rpi-zero-w-1.tar.xz
```

Write the newest image to a new Micro SD card and set things up as usual.  Before
stepping away, be sure to enable SSH and run this command to get the host key fingerprint.

```
pi@rpi-zero-w-1:~ $ ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
256 SHA256:o3yf+VIptOyDsEHBoZ7drmMTZcQDkDr2gh9KN6EBfZc root@(none) (ED25519)
```

Until the old keys are restored, use an alternate `known_hosts` file.  Make sure the fingerprint matches what's above.

```
dma@vestibule:~$ ssh -o UserKnownHostsFile=~/.ssh/RPI_SETUP_KH pi@192.168.1.22
The authenticity of host '192.168.1.22 (192.168.1.22)' can't be established.
ED25519 key fingerprint is SHA256:o3yf+VIptOyDsEHBoZ7drmMTZcQDkDr2gh9KN6EBfZc.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```
