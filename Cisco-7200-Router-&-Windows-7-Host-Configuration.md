**GNS3**

# Required Programs
*  VM PLayer 12 or Oracle Virtual Box
*  VMware-VIX-1.15 (for info see https://blogs.vmware.com/vix/2008/07/what-is-vix-and.html)
*  Windows Image (https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/)

This documentation is explained with VM Player 12.

# Copy Existing Host Machine to VMPlayer 12
1.  Go to directory under {VM images}
2.  Copy and paste the VM image in the same directory
3.  Open VMPlayer 12 and select open new VM
4.  Change VM name
5.  Choose option "I copied it"
6.  Start new VM to make sure it is working

# Add new Host VM template to GNS3
GNS3 requires VMWare-VIX. Go to edit > preferences > VMWare. Set vmrun.exe to "Path to vmrun" field. Without this configuration, it may give python exeption dialog.

![VMWare Pref](https://github.com/alperenp/GNS3/blob/master/images/preferences.PNG)

1.  Select browse end devices
2.  New appliance template
3.  Add new VMware VM
4.  Select new VM
New router addition is similar to adding new VM template except you select router and select outer image under {Cisco router image} directory.


# Add new Host VM template to GNS3
1.  Select browse end devices
2.  New appliance template
3.  Add an IOS router using a real image
4.  New Image
5.  On network adapters, increase slots for multiple connection of router. PA-2FE-TX is selected (FastEthernet).
Caution: After adding new router to GNS3, right click on it and select auto-idle. This is required for reducing resouce requirement of router image in idle.

**Router connected devices**
* Right click on router and select console and type `show ip interface brief`

**Router bindings all pools (see assinged IP addresses)**
* Right click on router and select console and type `show ip dhcp binding` 

# Example Router Configuration
![Sample Nodes](https://github.com/alperenp/GNS3/blob/master/images/samplenodes.PNG)
## R4 FastEthernet 2/1 static IP
Start R4 and right click on it. Select console.
1.  `enable`
2.  `config terminal`
3.  `interface fastethernet 2/1`
4.  `duplex full`
5.  `ip address 182.16.9.2 255.255.255.0`
6.  `no shutdown` (to enable configurations of interface)
7.  `end`

## R4 NVRAM method config
Open router console.
1.  `copy running-config startup-config`
2.  Press enter on incoming stages
3.  Check interface brief to see Method is changed into NVRAM or Manual.
**Caution:** If it is manual, try to restart router by stop and start.

## R6 FastEthernet 0/0 static IP
Open router console.
1.  `enable`
2.  `config terminal`
3.  `interface fastethernet 0/0`
4.  `ip address 182.16.9.1 255.255.255.0`
5.  `no shutdown` (to enable configurations of interface)
6.  `end`

## R6 FastEthernet 1/0 static IP
Open router console.
1.  `enable`
2.  `config terminal`
3.  `interface fastethernet 1/0`
4.  `ip address 182.16.10.1 255.255.255.0`
5.  `no shutdown` (to enable configurations of interface)
6.  `end`

## R6 NVRAM method config
Open router console.
1.  `copy running-config startup-config`
2.  Press enter on incoming stages
3.  Check interface brief to see Method is changed into NVRAM or Manual.
**Caution:** If it is manual, try to restart router by stop and start.

## R6 dhcp server
Open router console.
1.  `enable`
2.  `config terminal`
3.  `ip dhcp pool 6` (6 is given for id of dhcp server. Since 6 routers in network, it has basically given as 6)
4.  `network 182.16.10.0 255.255.255.0`
5.  `ip dhcp exlcuded-address 182.16.10.1` (disable giving this IP to incoming hosts since it has given to one side of R6 connection)
6.  `ip dhcp pool 6` (Because after executing step 5, it exits from dhcp-config command line)
6.  `default-router 182.16.10.1` (sets default gateway for network. **One host cannot go out or ping out of network without this command**)
7.  `end`
8.  `copy running-config startup-config`

## R6 Router RIP
This configuration will enable to routing between other routers.
Open router console.
1.  `enable`
2.  `config terminal`
3.  `router rip`
4.  `network 182.16.9.0`
5.  `network 182.16.10.0`
6.  `end`
7.  `copy running-config startup-config`

# Ping Windows Host
In order to ping Windows hosts, you should disable the firewall or give appropriate access to packets from firewall.

![Windows Firewall](https://github.com/alperenp/GNS3/blob/master/images/winfirewall.PNG)