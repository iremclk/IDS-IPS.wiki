* Disable the network adapter 3 connection

<img src="https://github.com/iremclk/IDS-IPS/blob/master/img/4.png" width="600">

* `Sudo nano /etc/network/interfaces `

<img src="https://github.com/iremclk/IDS-IPS/blob/master/img/5.png" width="600">

* Finally activate ip-routing

*  open /etc/sysctl.conf file with nano
*  Delete "#" head of the "net.ipv4.ip_forward=1"