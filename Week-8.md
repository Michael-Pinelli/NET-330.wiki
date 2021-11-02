# Configuring OSPF
## Router Config
* Create an instance for OSPF ```router ospf instance_number```
* Assign an area ```network network_address wildcard_mask area area_number```
* Send default route to other routers ```default-information originate```

# Configuring BGP
## Router Config
* Create an instance for BGP ```router bgp AS_num_of_router```
* Add the neighboring router to the config ```neighbor ip_of_neighbor remote-as AS_num_of_neighbor```
* Advertise network inside the AS ```network 192.168.0.0 mask 255.255.255.0```
* **If you are using OSPF and BGP, inside BGP config you must use the following command** ```redistribute ospf ospf_num```