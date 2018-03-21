Welcome to the invent wiki!
<html>
<head>
<title>samuel finley</title>
</head>
<body bgcolor="gray">

<fontcolor="red"> Routing IP Datagrams:
IP routing consists of deciding where to send a datagram based on its destination IP address. Direct delivery is possible if the destination machine lies on a network to which the sending machine attaches. If the sender cannot reach the destination directly, the sender must forward the datagram to a router.<p></p> The general paradigm is that hosts send indirectly routed datagrams to the nearest router; the datagrams travel through the Internet from router to router until they can be delivered directly across one physical network.

<body background="40001102-developer-wallpapers.jpg">

The above figure depicts an example of a singly homed host that must route datagrams. The host must choose to send a datagram either to route R1 or to route R2, because each router provides the best path to some destinations.

Direct and Indirect Delivery:
<article>
  <marquee driction="left-side"><font color="red">created by star network you can connect us @ www.starnetwork.org.in</font></marquee>
  <h1>Google Chrome</h1><p>Google Chrome is a free, open-source web browser developed by Google, released in 2018.</p>
</article>
The routing can be divided into two forms: direct delivery and indirect delivery. Direct delivery, the transmission of a datagram from one machine across a single physical network directly to another, is the basis on which all Internet communication rests.
 Two machines can engage in direct delivery only if they both attach directly to the same underlying physical transmission system.<p></p> Indirect delivery occurs when the destination is not on a directly attached network, forcing the sender to pass the datagram 
to a router for delivery.

Routing with IP Addresses:

When IP software looks up a route, the algorithm produces the IP address of the next machine to which the datagram should be sent; IP passes the datagram and next hop address to network interface software. Transmission of a datagram from one machine to 
next always involves encapsulating the datagram in a physical frame, 
mapping the next hop internet address to a physical address, and sending the frame using the underlying hardware.

The Internet routing algorithm is a table driven and uses only IP addresses. Although it is possible for a routing table to contain a host-specific destination address, most routing tables contain only network addresses, keeping routing tables small.
 Using a default route can also help keep a routing table small,
 especially for hosts that can access only one router.

(iii) Error and Control Messages (ICMP):
The Internet Control Message Protocol allows router to send error or control messages to other routers or hosts; <P></P>ICMP provides communication between the Internet Protocol software on one machine and the Internet Protocol software on another. ICMP includes
 source quench messages that retard the rate of transmission,
 redirect messages that request a host to change its routing table, and echo request/reply messages that hosts can use to determine whether a destination can be reached. An ICMP message travels in the data area of an IP datagram and has three fixed-
length fields at the beginning of the message:
 an ICMP message type field, a code field, and an ICMP checksum field. The message type determines the format of the rest of the message as well as its meaning.

When a datagram causes an error, ICMP can only report the error condition back to the original source of the datagram; the source must relate the error to an individual application program or take other action to correct the problem.

6. Protocol Layering
Protocols are the standards that specify how data is represented when being transferred from one machine to another. Protocols specify how the transfer occurs, how errors are detected, and how acknowledgements are passed. To simplify protocol design and implementation,
 communication stacks are segregated into layers that can be solved independently. Each layer is assigned a separate protocol.

The idea of layering is fundamental because it provides a conceptual framework for protocol design.

ISO 7-Layer Reference Model:<address>
Written by <sheikh ="sheikhmahe58@gmail.com">Jon Doe</a>.<br> 
Visit us at:<br>sheikhmahe58@gmail.com<br>
Box 564, Disneyland<br>
USA
</address>
<img src="tiger.zinda.hai.jpg" alt="The Pulpit Rock" width="304" height="230">
</figure><p></p></body>
</html><audio controls>
  <source src="horse.ogg" type="audio/ogg">
  <source src="horse.mp3" type="audio/mpeg">
  tarenaam.</audio><font color="red">download the song</font>
<figure>

