I have zero experience with the Scapy library for Python, as I am primarily data oriented. Here is what I’ve been able to cobble together for this assignment.

# Jupyter box 1
`#We need to import the scapy library, in this case everything (*)`
`from scapy.all import *`

`#Read in a trace of packets from a file`
`pkts = rdpcap("intro-wireshark-trace1.pcap”)`

This one is pretty self explanatory for a Python user. You’re importing Scapy and then you’re assigning the contents of the pcap file (whatever that file format is) to pkts.

# Jupyter box 2
`pkt = pkts[1]`

`# Do checks on what types are in the packet`
`eth = Ether in pkt`
`print(eth)`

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

# Jupyter box 4

