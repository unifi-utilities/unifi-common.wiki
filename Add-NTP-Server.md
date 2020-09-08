The UDMpro does not provide a ntp-server for your local network. It could be easily added by using the following command:

`podman run --restart always --name ntp --detach=true --publish=123:123/udp --cap-add=SYS_TIME -e TZ="Europe/Berlin" tusc/chrony-udm:latest`

You have to follow Instructions [on-boot-script](https://github.com/boostchicken/udm-utilities/tree/master/on-boot-script) first.

You'll get a lightweight (about 3MB) ntp-server which can be addressed from every (V)LAN at the gateways IP.