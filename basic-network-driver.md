# basic network driver testing method.
## ip route table.
> when 169.254.0.0/16 address is destination address, the packet will be routed to device eth0.

> also, the source address will be 169.254.46.95, ( router IP address ).

> but if source IP == dest IP , the eth0 device is not used, but lo device is used.

```
pi@raspberrypi:~$ ip route
default via 10.0.2.2 dev usb0 proto dhcp src 10.0.2.15 metric 202 
10.0.2.0/24 dev usb0 proto dhcp scope link src 10.0.2.15 metric 202 
169.254.0.0/16 dev eth0 scope link src 169.254.46.95 metric 203 
```