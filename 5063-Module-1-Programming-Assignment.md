I have zero experience with the Scapy library for Python, as I am primarily data oriented. Here is what I’ve been able to cobble together for this assignment.

# Jupyter box 1
`#We need to import the scapy library, in this case everything (*)`
`from scapy.all import *`

`#Read in a trace of packets from a file`
`pkts = rdpcap("intro-wireshark-trace1.pcap”)`

This one is pretty self explanatory for a Python user. You’re importing Scapy and then you’re assigning the contents of the pcap file (whatever that file format is) to pkts.

# Jupyter box 2
`pkt = pkts[1]`

Since Python is zero indexed, pkts[1] is the second packet in the list and this is storing it as pkt.

`# Do checks on what types are in the packet`
`eth = Ether in pkt`
`print(eth)`

If you didn’t put 2 and 2 together (like I didn’t), you might be wondering “what the hell is ether???”

It’s ethernet. Duh. Ether is Scapy's name for the Ethernet layer. Ether in pkt asks whether this packet has one, and the answer is a bool. Does this packet have an ethernet layer?

The result is true, so there’s an ethernet layer here.

`# You can get the name of the layers in the packet (requesting a specific one)`
`layer = pkt.getlayer(0)`
`print(layer)`

So it’s all starting to come together. We’re looking at layer one of this packet and seeing what’s being encoded here. You can us pkt.getlayer(0) to see what’s in the outermost layer of this packet. That’s why you see the zero; outermost and everything inside it! It’s like a Matroska doll apparently, where getlayer(1) would skip the first item, getlayer(2) would skip the first two items and so on.

`# or, there's a variable within the pkt structure indicating the name of the type`
`exp = pkt.name`
`print (exp)`

This just gives you the name of the first layer.

`# You can list all the available protocols - won't, since it's large`
`#ls()`

If you’re familiar with terminal, ls just lists the directories of your drive. Assuming ls here follows the same concept.

`# Or list the fields in a particular layer`
`ls(Ether)`

This lists the fields an Ethernet header has: destination, source, and type. It's the template, not this packet, which is why the addresses show None. To see this packet's actual values, use ls(pkt) or pkt[Ether].show().

# Jupyter box 3
`# Dump the packet contents in hex`
`hexdump(pkt)`

Now this is the part where it starts getting bad for me. Yeah, this dumps the contents of the second packet. Yup, I see rows that iterate going down in hex format.

Not too bad, though. Look at 0000:

``````
Destination: 33 33 00 00 00 01 
Source:      00 50 F1 80 00 00 
Type:        86 DD 
Payload.     60 00...
``````

# Jupyter box 4
`# Dump the packet in a nice format`
`pkt.show()`

This shows the formatting for the packet in a more readable format. It takes the raw bytes and turns into into named fields. So you can see the MAC address here, for example.

# Jupyter box 5
`# You can manipulate the packet through fields`

`pkt.dst = "11:22:33:44:55:66"`

`pkt.show()`

This changes the destination of the packet to 11:22:33:44:55:66

# Assignment
`Your task for the graded portion of this lab is to iterate (loop) over all the packets loaded into the pkts array from the first cell and for each packet, ONLY if it includes Ether, change its source address to 11:11:11:11:11:11 and its destination address to 22:22:22:22:22:22. Do not add to or remove packets from the array.`

So, using the “for x in y:” format, I’m just looping through everything and changing source and destination where I see Ether.

``````
for ___ in ___:
    if ___ in ___:
        ___ = "11:11:11:11:11:11"
        ___ = "22:22:22:22:22:22”
``````

`for p in pkts:`
That’s for each item in packets...

`if Ether in p:`
If the packet contains ethernet…

``````
        p[Ether].src = "11:11:11:11:11:11"
        p[Ether].dst = "22:22:22:22:22:22"
``````

So we end with:

``````
for p in pkts:
    if Ether in p:
        p[Ether].src = "11:11:11:11:11:11"
        p[Ether].dst = "22:22:22:22:22:22”
``````