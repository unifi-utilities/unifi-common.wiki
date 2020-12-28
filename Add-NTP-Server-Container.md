The UDMpro does not provide an NTP server for your local network. It can be easily added by using the following command:

`podman run --restart always --name ntp --detach=true --publish=123:123/udp --cap-add=SYS_TIME -e TZ="Europe/Berlin" tusc/chrony-udm:latest`

You have to follow the instructions to setup [on-boot-script](https://github.com/boostchicken/udm-utilities/tree/master/on-boot-script) first. You'll get a lightweight (about 3MB) NTP server which can be addressed from every (V)LAN at the gateway's IP.  For more information, visit the Docker project page at https://hub.docker.com/r/tusc/chrony-udm. 