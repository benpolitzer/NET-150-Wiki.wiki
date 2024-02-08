In this lab, we used Wireshark to observe communication between two devices with a focus on MAC addresses.

***
Knowing how to start a capture of a device with Wireshark and then stop it to observe the results is very useful.

***
I had some trouble finding differentiating between source and destination MAC addresses but that was because I was looking in the wrong place. 

***
### What is a MAC address and what are its components?
A MAC address is a 12-bit hexadecimal number that is assigned to every device on a given network. MAC addresses consist of the Block ID and the Device ID. The first six characters are the Block ID and the rest are the Device ID.

https://www.techtarget.com/searchnetworking/definition/MAC-address#:~:text=A%20MAC%20address%20(media%20access%20control%20address)%20is%20a%2012,network%20interface%20card%20(NIC).

### How to get a MAC address.
By using WireShark or by navigating to system information on most devices. 

### What is Wireshark and how is it used? 
Wireshark is used to visualize network traffic to and from your network. To use it, you must select a network interface and then click the Start button to begin a capture. You can then stop your capture when you are finished.

### How do you find a protocol in Wireshark?
To display protocols, type the name of the protocol in the display filter.
https://www.wireshark.org/docs/wsug_html_chunked/ChWorkDisplayFilterSection.html#:~:text=To%20only%20display%20packets%20containing,in%20the%20display%20filter%20toolbar.
