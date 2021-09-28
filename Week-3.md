# DHCP Setup

## Creating DHCP Pools
* Click on the server, go to services tab, select DHCP and turn it on.
* Fill out the basic information, gateway IP, starting IP address, DNS server address, subnet mask, how many clients you want in that pool

## Assigning IP Helper Addresses
* Firstly, interface with the vlan you want to help find the DHCP server Ex: ```interface vlan 100```
* Next, tell it the IP of the DHCP server Ex: ```ip helper-address 10.15.0.2```
* Repeat for all vlans
