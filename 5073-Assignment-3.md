1. Why would you want to filter traffic?
   * NO To ensure adherence to best practices in Internet routing
   * NO TO ensure priority traffic
2. When doing address translation for the purposes of port forwarding, which field(s) need to get modified on the ingress direction.  Select all that apply.
   * NO Source ones
3. What table is used for the following command: iptables -A FORWARD -m state --state ESTABLISHED,RELATED -j ACCEPT
   * NO nat
   * NO it does not target a table
4. In a practice exercise, we ran a command, 'iptables -t nat -A PREROUTING -d 111.111.0.1 -p tcp --dport 1000 -j DNAT --to-destination 10.10.0.2'.  What is this doing?
   * For ingress traffic destined to the public facing IP address of the gateway (111.111.0.1), it translates the destination to 10.10.0.2, a private IP address of an internal host.
5. Round robin is an example load balancing scheduling algorithm (choosing a backend server).  It can ensure the load on each server is roughly the same, assuming which of the following.
   * Each request takes roughly the same amount of processing to handle.
6. In the command 'ipvsadm -A -t 207.175.44.110:80 -s rr', which of the following best describes what it is doing?
   * NO Adding a backend server to the service running at IP address 207.175.44.110 port 80, and add it to the round robin scheduler.
   * NO Adding a backend server with IP address 207.175.44.110 to all traffic destined to port 80, and add it to the round robin scheduler.
7. In the context of quality of service, which of the following best defines shaping.
   * Ensuring a given class of traffic conforms to desired properties such as rates
8. In the context of quality of service, which of the following best defines scheduling.
   * Determining which packet to transmit next and which packets to drop
9. In traffic shaping two key properties are traffic rate and allowed burst, In the token bucket algorithm, which correctly associates the concept in the algorithm and the assocated key property
   * rate at which tokens are added to the bucket, and depth of the bucket.
10. Given 'tc qdisc add dev eth0 root handle 1: tbf rate 1mbit burst 32kbit latency 400ms', what queueing discipline is used.
   * The token bucket filter (tbf) qdisc