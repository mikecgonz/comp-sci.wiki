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

It’s ethernet. Duh. It’s a bool. Does this packet have an ethernet layer?

The result is true, so there’s an ethernet layer here.

`# You can get the name of the layers in the packet (requesting a specific one)`
`layer = pkt.getlayer(0)`
`print(layer)`

`# or, there's a variable within the pkt structure indicating the name of the type`
`exp = pkt.name`
`print (exp)`

`# You can list all the available protocols - won't, since it's large`
`#ls()`

`# Or list the fields in a particular layer`
`ls(Ether)`

# Jupyter box 3
`# Dump the packet contents in hex`
`hexdump(pkt)`

# Jupyter box 4
`# Dump the packet in a nice format`
`pkt.show()`

# Jupyter box 5
`# You can manipulate the packet through fields`

`pkt.dst = "11:22:33:44:55:66"`

`pkt.show()`

# Assignment
`Your task for the graded portion of this lab is to iterate (loop) over all the packets loaded into the pkts array from the first cell and for each packet, ONLY if it includes Ether, change its source address to 11:11:11:11:11:11 and its destination address to 22:22:22:22:22:22. Do not add to or remove packets from the array.`

So, using the “for x in y:” format, I’m just looping through everything and changing source and destination where I see Ether.