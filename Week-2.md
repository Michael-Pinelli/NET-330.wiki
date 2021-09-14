# Important Commands for Packet Tracer

## Switch Commands
* Let's you configure multiple ports at one time
```
interface range FastEthernet 0/x-y
```
* Defines the vlan for all ports in the range
```
switchport access vlan x
```
* Turns on routing on multilayer switches
```
ip routing
```
* Brings you into vlan interface config mode
```
interface vlan (vlan#)
```
* Set the ip address of 10.25.100.1 for vlan 100 on a routing switch (NOTE: This only needs to be set on the router-switch acting as the gateway for the vlan)
```
ip address 10.25.100.1 255.255.255.0
```