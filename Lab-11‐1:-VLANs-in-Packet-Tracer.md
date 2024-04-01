In this lab we set up VLANs for the engineering, marketing, and accounting departments using three truncated switches. We configured switch access ports and trunk ports to allow PCs on the same VLAN to communicate with one another, but not PCs on other networks.
***
The VLAN Database tab can be used to set up VLANs which can then be assigned to different interfaces whether that be FastEthernet or GigabitEthernet ports.
***
I initially used the FastEthernet ports as the truncated ports which I realized was a mistake almost immediately. I then used the GigabyteEthernet ports instead on each switch.
***
To create a VLAN on a switch in Packet Tracer, the user must navigate to the VLAN Database tab where a name can be associated to a number for a specific VLAN. 

To configure an interface as an Access port, the user must choose what VLAN they want to be associated with the interface/port and then connect the respective device to it.

Lastly, if the user wants to set up an interface as a Trunk port, they must change the type from Access to Trunk and then disable all options but the VLANs they want to pass through the port to truncated switches. 