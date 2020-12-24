# Update your MacVLAN containers to have hardcoded MAC addresses
This will clean up your client history and make UniFi less confused

Steps
1. Run https://github.com/boostchicken/udm-utilities/blob/master/cni-plugins/install-cni-plugins.sh.  This will update your CNI drivers from 0.8.6 to 0.9.0
2. Modify all .conflist files to have a MAC address like seen [here](https://github.com/boostchicken/udm-utilities/blob/26015de44be760f7ee0c5949392aff5a9d3ed94d/cni-plugins/20-dns.conflist#L9). Please generate your own MAC.  [This](https://onlinerandomtools.com/generate-random-mac) tool is useful
3. Modify 10-dns.sh and change the URL on line 34 to [this](https://github.com/boostchicken/udm-utilities/blob/9a6a49ec2d3993061929c6cd2b1cf7cbafe40cb6/dns-common/on_boot.d/10-dns.sh#L34) or just replace the file all together. [Link to full diff](https://github.com/boostchicken/udm-utilities/commit/9a6a49ec2d3993061929c6cd2b1cf7cbafe40cb6)