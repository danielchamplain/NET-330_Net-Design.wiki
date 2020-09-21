# Subnet Design in Packet Tracer

Step one is to make sure your design addressing is done for what you need in the network.
Next build the network insuring to connect everything to the proper ports.
in our case we added VLANs 
## Add vlans to the vlan database
100 and 110 to all
130 (Lab1) in East-02 switch only
140 (Lab2) in West-02 switch only

 
I manually added the vlans in the GUI
All edge switches assigned VLAN 100 (FacStaff) on ports 4-12 
All edge switches assigned VLAN 110 (Student) on ports 13-20
East-Edge-02 assigned VLAN 130 (Lab1) on ports 21-24
West-Edge-02 assigned VLAN 140 (Lab2) on ports 21-24

The commands I used were
* enable
* config terminal
* interface range FastEthernet0/4-12 
* switchport access vlan 100

* enable
* config terminal
* interface range FastEthernet0/13-20 
* switchport access vlan 110

On the East-Edge-02
* enable
* config terminal
* interface range FastEthernet0/21-24 
* switchport access vlan 130

On the West-Edge-02
* enable
* config terminal
* interface range FastEthernet0/21-24 
* switchport access vlan 140

Configure FastEthernet 0/1 as trunk port for the appropriate vlans

## On the east router
* enable
* config terminal
* ip routing
* interface vlan 100
* ip address 10.25.100.1 255.255.255.0
