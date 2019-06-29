# Attack Scenario

<img src="https://github.com/iremclk/IDS-IPS/blob/master/img/1.png" width="600">

## Machines used in Application
* Vmware workstation 15 pro
* Vmware workstation 15 player 
* Victim machine(ubuntu14.04)
* Attacker machine(kali)
* Snort-Router machine(ubuntu14.04)
* Normal-user machine(ubuntu14.04)
### Step 1 : Setup Virtual Switches in VMware Workstation
`edit->virtual network editor->Add Network`

<img src="https://github.com/iremclk/IDS-IPS/blob/master/img/2.png" width="600">

**Interface Plan**

<img src="https://github.com/iremclk/IDS-IPS/blob/master/img/table.PNG" width="600">

### Step 2 :Setup Snort-Router Virtual Machine

* Disable the network adapter 3 connection

<img src="https://github.com/iremclk/IDS-IPS/blob/master/img/4.png" width="600">

* `Sudo nano /etc/network/interfaces `

<img src="https://github.com/iremclk/IDS-IPS/blob/master/img/5.png" width="600">

* Finally activate ip-routing

*  open /etc/sysctl.conf file with nano
*  Delete "#" head of the "net.ipv4.ip_forward=1"