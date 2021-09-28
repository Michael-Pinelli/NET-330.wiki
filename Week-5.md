# Setting up NAT

## Configuring Static NAT
* Select the interface you want to use as the _inside_ Ex: ```interface _FastEthernet_ 0/0```
* Assign it to be the inside of the network Ex: ```ip nat inside```
* Do the same for outside, except use ```ip nat outside``` on the outside interface
* Create the rule with ```ip nat inside source static _internal-ip_ _external-ip_```

## Configuring PAT
* Use the steps above to configure your inside and outside interfaces
* Create an address pool Ex: ```ip nat pool _pool-name_ _starting-pool-address_ _last-pool-address_ netmask _netmask_```
* Create an access list Ex: ```access-list 1 permit _internal-ip_ _wild-card-ip_```
* Assign pool and access list to interface Ex: ```ip nat inside source list 1 pool _pool-name_ overload```

## Helpful commands
* Show NAT Table Ex: ```show ip nat translations```