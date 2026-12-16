1. Which of the following is a benefit of virtualization.  Select all that apply.
   * Simpler deployment
   * More efficient use of resources
2. If you want to know what a given veth device is paired to, how could you figure that out.  Select all that apply.
   * Using scapy (to generate a packet) and tshark to inspect
   * Using ethtool combined with 'ip link'
3. True or False.  Only one side of a veth pair can reside inside of a namespace that is not the root namespace?
   * False
4. Once you've moved a veth device into a namespace nsDemo, it does not show up with 'ip link'.  Running a command like 'ip link set vethZ netns nsDemo-new' will not work.  How can you move that veth to the other namespace?
   * Run the command from within the current namespace.  'ip netns exec nsDemo ip link set vethZ netns nsDemo-new'
5. In Docker networking, what is docker0?
   * The default bridge that each of the veth devices in the root namespace connect to.
6. True or False.  Docker does not use network address translation in any aspect of docker networking.
   * false