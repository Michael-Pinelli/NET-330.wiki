# Setting up NAT

## Configuring Static NAT
* Select the interface you want to use as the inside Ex: ```interface FastEthernet 0/0```
* Assign it to be the inside of the network Ex: ```ip nat inside```
* Do the same for outside, except use ```ip nat outside``` on the outside interface
* Create the rule with ```ip nat inside source static {internal-ip} {external-ip}```

## Configuring PAT
* Use the steps above to configure your inside and outside interfaces
* Create an address pool Ex: ```ip nat pool {pool-name} {starting-pool-address} {last-pool-address} netmask {netmask}```
* Create an access list Ex: ```access-list 1 permit {internal-ip} {wild-card-netmask}```
* Assign pool and access list to interface Ex: ```ip nat inside source list 1 pool {pool-name} overload```

## Helpful commands
* Show NAT Table Ex: ```show ip nat translations```