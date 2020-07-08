Welcome to the udm-utilities wiki!

# Firmware Upgrades
Some UDMs may still be on older firmware versions even though automatic updates is enabled. For those, a manual upgrade is easy to do. 

As of July 7, 2020, the latest stable release of UDM firmware is [1.7.2](https://community.ui.com/releases/UniFi-Dream-Machine-Firmware-1-7-2/0fc1565d-50e0-4474-a5f3-1017a6728f4d). This link contains instructions and a hash of the file, but if you want to get straight to it, simply follow these steps: 

1. SSH to your UDM, eg: `ssh root@192.168.1.1` (using the IP address of your UDM/UDMP)
2. Run `ubnt-upgrade https://fw-download.ubnt.com/data/udm/2112-udmpro-1.7.3-rc.1-8785636f525b49d4b502e851bda750a4.bin`