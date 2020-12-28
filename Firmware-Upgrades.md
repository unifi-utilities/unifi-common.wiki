# Firmware Upgrades
Some UDMs may still be on an older firmware version even though automatic updates is enabled. A manual firmware upgrade is the recommended approach, and is easy to do. 

As of December 28, 2020, the latest official release of UDM firmware is [1.8.4](https://community.ui.com/releases/UniFi-Dream-Machine-Firmware-1-8-4/2c7df479-864c-4c9d-8b7d-88830463bf67). The link contains instructions and a hash of the file, but if you want to get straight to it, simply follow these steps: 

1. SSH to your UDM, eg: `ssh root@192.168.1.1` (using the IP address of your UDM/UDMP)
2. Run the following command, depending on your type of UDM:
   * **UDM**: `ubnt-upgrade https://fw-download.ubnt.com/data/udm/f6a6-udm-1.8.4-271589fa58e34a9b964ab1f15e27ac39.bin`
   * **UDM Pro**: `ubnt-upgrade https://fw-download.ubnt.com/data/udm/a9f9-udmpro-1.8.4-e2656e46c0954ee6a21d4c1e701ac3b3.bin`

***

To see the latest official (stable) releases at Ubiquiti, use this search query:  
[https://community.ui.com/search/releases/?q=UniFi%20Dream%20Machine%20Firmware](https://community.ui.com/search/releases/?q=UniFi%20Dream%20Machine%20Firmware).

To access beta versions, [log into your UI account](https://account.ui.com/), go to Early Access Programs (left/vertical navigation), and agree to the terms for using beta releases.