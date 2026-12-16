1. Why would you want to filter traffic?
   * 
2. When doing address translation for the purposes of port forwarding, which field(s) need to get modified on the ingress direction.  Select all that apply.
   * 
3. What table is used for the following command: iptables -A FORWARD -m state --state ESTABLISHED,RELATED -j ACCEPT
   * 
4. In a practice exercise, we ran a command, 'iptables -t nat -A PREROUTING -d 111.111.0.1 -p tcp --dport 1000 -j DNAT --to-destination 10.10.0.2'.  What is this doing?
   * 
5. Round robin is an example load balancing scheduling algorithm (choosing a backend server).  It can ensure the load on each server is roughly the same, assuming which of the following.
   * 
6. In the command 'ipvsadm -A -t 207.175.44.110:80 -s rr', which of the following best describes what it is doing?
   * 
7. In the context of quality of service, which of the following best defines shaping.
   * 
8. In the context of quality of service, which of the following best defines scheduling.
   * 
9. In traffic shaping two key properties are traffic rate and allowed burst, In the token bucket algorithm, which correctly associates the concept in the algorithm and the assocated key property
   * 
10. Given 'tc qdisc add dev eth0 root handle 1: tbf rate 1mbit burst 32kbit latency 400ms', what queueing discipline is used.
   * 