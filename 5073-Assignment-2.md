1. What does the Internet Protocol (IP) provide?
   * It enables communication between multiple, heterogeneous networks
2. In IPv4 addressing, what does the 16 signify in the following 10.11.0.0/16
   * It is the number of upper order bits that uniquely specify the group of IP addresses in that subnet.
3. What does via do in 'ip route add'?  e.g., ip route add 11.11.0.0/16 via 192.168.2.1 dev eth3 vs ip route add 11.11.0.0/16 dev eth3.
   * Linux will ARP for the destination in the packet (without via), or ARP for the next hop (with via).
4. Which of the following are needed for configuration in the Bird routing daemon to configure a BGP peering session? Select all that apply
   * Autonomous System (AS) number of neighbor
   * IP address of neighbor
5. Which of these organization provides a collection of real routing tables that individuals can download.
   * RIPE
6. Which command would output the current routing table in the Bird routing daemon?
   * birdc show route all
7. Which of the following is a reason why a tool like ExaBGP is useful?
   * It provides a means to emulate a large set of network nodes as a single process.  (or, So we don't have to build out a full Internet topology to be able to experiment with real Internet routes)