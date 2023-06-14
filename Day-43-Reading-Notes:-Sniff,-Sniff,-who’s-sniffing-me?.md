# I always fell like, somebodies watching me
“Why should I care?” I hear you ask, well I'll tell you.  If you don’t like to be spied on, or if you like to feel secure in your network, then this really matters.
1. Explain a Sniffing attack using non-technical terms.
This style of attack is akin to someone tapping a phone and listening in, instead of phone it’s the traffic on a particular network.
2. What are the two types of sniffing attacks and what are some pros and cons of each approach?
**Passive Sniffing**: this happens at the hub level and works by capturing all the web traffic on one port and then sends all that to another port, this is a really quiet method and can result in a nefarious actor spying on the network for a long time w/out being noticed. Hubs are on there way out and being replaced by switches. This makes this attack less effective and that leads us to Active sniffing
**Active Sniffing**: sniffer floods a switch w/ bogus requests so that the CAM table gets full, then the switch will send the network traffic to all the ports, making it so the attacker can monitor all the traffic on a switch.
3. How does encryption protect traffic against sniffing attacks?
Encrypting all the traffic that leaves your system will ensure that even if the traffic is monitored or sniffed, the attacker can’t understand it. The attacker could still capture the traffic and work towards decrypting it. 
## I wanna know more about!!!
What’s a CAM table? (content addressable memory) CAM table is a system memory construct used by ethernet switch logic which stores info such as MAC addresses available on physical ports w/ there associated VLAN Parameters.
What are VLAN parameters? 