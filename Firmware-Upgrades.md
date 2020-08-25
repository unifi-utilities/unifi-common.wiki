# Firmware Upgrades
Some UDMs may still be on older firmware versions even though automatic updates is enabled. For those, a manual upgrade is easy to do. 

As of August 25, 2020, the latest stable release of UDM firmware is [1.8.0](https://community.ui.com/releases/UniFi-Dream-Machine-Firmware-1-8-0/deabc255-a081-49ba-8f51-131f3a13000a). This link contains instructions and a hash of the file, but if you want to get straight to it, simply follow these steps: 

1. SSH to your UDM, eg: `ssh root@192.168.1.1` (using the IP address of your UDM/UDMP)
2. Run the following command, depending on your type of UDM:
   * **UDM**: `ubnt-upgrade https://fw-download.ubnt.com/data/udm/bf6a-udm-1.8.0-rc.16-be8c43d6d3524b9d9198053fce49bef3.bin`
   * **UDM Pro**: `ubnt-upgrade https://fw-download.ubnt.com/data/udm/0974-udmpro-1.8.0-f7d38e82e05c4febb5da3c0dbdb487d4.bin`
