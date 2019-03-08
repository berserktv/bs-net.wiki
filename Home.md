Simple network "shell" extension for wlan/ethernet

example used in /eth/network/interfaces:  

***
auto eth0  
     iface eth0 inet manual  
     up /etc/network/eth-manual $IFACE up  
     down /etc/network/eth-manual $IFACE down  

***

gui => Kodi plugin "script.berserk.network"
