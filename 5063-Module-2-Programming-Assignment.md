# Instructions

For this assignment you'll be creating a simulation for a simple Router like BGP.

There will be a python class Router that you will need to implement the following functions:

update(Route r) - for the case when a router received a route advertisement (which can be a new one, or an update the function needs to store the route in the RIB).
withdraw(Route r) - for the case when a router receives a route withdraw message.  The function needs to delete the route in the RIB 
nexthop(string ipaddr) - given ipaddr in a.b.c.d format as a string (e.g., "10.1.2.3"), perform a longest prefix match in the RIB.  Select the best route among multiple routes for that prefix by path length.  if same length, return either.
Note: the RIB is the routing information base, which stores all of the routes received.  A given prefix can have multiple routes (next hops), and an IP address may match more than one entry in the RIB - which is where longest prefix matching comes in.

Provided for you is bgpLikeSim.py.  In it, there are instructions on code you need to write.

There are test cases provided as well (in the function test_cases()) - those are the exact ones that will be used for grading.  

# My Notes

This is way more complex than the last lab. There are four main pieces to it:

## How the RIB is stored

``````
rib = {
  "10.0.0.0/24": [ Route from 1.1.1.1 (path [3,4,5]),
                   Route from 2.2.2.2 (path [1,2]) ],
  "10.0.0.0/22": [ Route from 2.2.2.2 (path [4,5,7,8]) ],
}
``````
The class defines the structure.
* Prefix: 10.0.0.0
* Prefix_len: 24
* “- ASPATH: “ string
* Path: 
* Neighbor: 

## update
For this one, you need to define the update function to get the RIB to reflect what the neighbor told you about the prefix.
``````
def update(self, rt):
``````

You want to be able to do something like this to update a route:

`rtr.update(Route("2.2.2.2", "10.0.0.0", 24, [1, 22, 33, 44]))`

### Step 1
``````
def update(self, rt):
    # Step 1: get this route's key, e.g. "10.0.0.0/24"
    key = ________
``````

It looks like the string we need is pix_str for the rt, sooo…
``````
def update(self, rt):
   key = rt.pfx_str()
``````

### Step 2
``````
    # Step 2: if this prefix isn't in the RIB yet, give it an empty list
    if key not in ________:
        self.rib[key] = ________
``````

If there’s nothing from the rib here and you don’t want to kick back an error, you look in the self.rib and add its key.
``````
if key not in self.rib:
    self.rib[key] = []
``````

### Step 3
``````
    # Step 3: keep every route EXCEPT one from the same neighbor
    new_list = []
    for r in self.rib[key]:
        if r.neighbor != ________:
            new_list.append(r)
``````

Here, you need to look where the neighbor for the original route (r) doesn’t match the new route (rt) and append to the new list.

``````
new_list = []
for r in self.rib[key]:
    if r.neighbor != rt.neighbor:
        new_list.append(r)
``````

### Step 4
``````
    # Step 4: add the new route, then save the list back into the RIB
    new_list.append(________)
    self.rib[key] = ________
``````

On the new list, you append to rt (the new one), key to new list.
``````
    new_list.append(rt)
    self.rib[key] = new_list
``````
## withdraw

### Step 1

``````
def withdraw(self, rt):
    key = ________

    if key not in self.rib:
        ________
``````

You can steal the k key line from the last function. For the command, just use return. 

``````
def withdraw(self, rt):
   key = rt.pfx_str()
   if key not in self.rib:
        return
``````

### Step 2
``````
    new_list = []
    for r in self.rib[key]:
        if r.neighbor != ________:
            new_list.append(r)

    if len(new_list) == 0:
        del ________
    else:
        self.rib[key] = ________
``````

Stealing a lot from update, but the delete is new. If the new_list brings back a 0 length, delete that key, otherwise new_list.

``````

    new_list = []
    for r in self.rib[key]:
        if r.neighbor != rt.neighbor:
            new_list.append(r)

    if len(new_list) == 0:
        del self.rib[key]
    else:
        self.rib[key] = new_list
``````

## next_hop

### Step 1
``````
def next_hop(self, ipaddr):
    retval = None
    ip_bin = ________
``````

Hm. I honestly couldn’t get the one below. I’m not familiar with this helper at all.

``````
def next_hop(self, ipaddr):
    retval = None
    ip_bin = self.convertToBinaryString(ipaddr)
``````

### Step 2
``````
    best_len = -1
    best_routes = None

    for pfx in self.rib:
        routes = self.rib[pfx]
        first = routes[0]
        plen = first.________
        pfx_bin = self.convertToBinaryString(first.________)
``````

The p length is prefix_len and the binary string is the IP address.

``````
    best_len = -1
    best_routes = None

    for pfx in self.rib:
        routes = self.rib[pfx]
        first = routes[0]
        plen = first.prefix_len
        pfx_bin = self.convertToBinaryString(first.prefix)
``````

### Step 3
``````
        if ip_bin[:plen] == pfx_bin[:plen]:
            if plen > ________:
                best_len = ________
                best_routes = ________
``````

If p length is more than the best length, make p len the new best length. Then set routes as the best_routes

``````
        if ip_bin[:plen] == pfx_bin[:plen]:
            if plen > best_len:
                best_len = plen
                best_routes = routes
``````

#### Step 4
``````
     if best_routes == None:
        return ________

    best = best_routes[0]
    for r in best_routes:
        if len(r.path) < len(________.path):
            best = ________

    return best.________
``````

``````
     if best_routes == None:
        return ________

    best = best_routes[0]
    for r in best_routes:
        if len(r.path) < len(________.path):
            best = ________

    return best.________
``````