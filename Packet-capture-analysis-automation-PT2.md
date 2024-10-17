# V2 Script Changes

### Library changes 

**1.** **Scapy to dpkt**  
Perhaps the most impactful aspect of the changes is using dpkt instead of Scapy - this is due to a few reasons:

1. Scapy handles layer traversal automatically - which is good to slim down on the number of lines and make it more readable, but it also introduces complexity that analyzing a pcap of a larger size could do without. Utilizing dpkt will require manual traversal; it's not the biggest deal, just note that checks will need to be performed each time you want to traverse a layer. For example:

```
    for timestamp, packet in pcap:
        eth = dpkt.ethernet.Ethernet(packet)
        if isinstance(eth.data, dpkt.ip.IP):
            ip = eth.data
            if isinstance(ip.data, dpkt.tcp.TCP):
```

Versus Scapy

```
    for pack in capture:
        if pack.haslayer(TCP):
```

2. dpkt handles packets as a bytestream, where as scapy handles packets at a higher level of abstraction - the specific layers in a packet are handled as python objects, like IP, TCP, and Ethernet. 

**2.** **Introducing PCAPParallel**

Another impactful change is the introduction of the PCAP-Parallel library, by @hardaker. As the name suggests, it allows a user to process packet captures using multicore systems. I am using a quad core processor (though it's a bit dated at this point) so your mileage may vary.

### Considerations

**1.** **Limitations**

This script isn't doing anything crazy or complex, simply parsing the pcap for information. Perhaps crafting packets would be more resource intensive, especially if you're introducing scapy again - scapy being more user friendly for packet crafting than dpkt. 

**2.** **Duration comparisons**

Based on the pcap with 4M packets inside:
* Scapy w/out parallel: 689 seconds, 5,800 packets/second
* dpkt w/ parallel: 14 seconds, 285,000 packets/second
* Scapy w/ parallel: 155 seconds, 25,800 packets/second

It is clear that when parsing packets that the dpkt library is much more effective at achieving the same results, though with parallel processing, Scapy receives a boost to the tune of 4.4X efficiency (on my hardware) - not something to scoff at.

### Parallel processing

**1.** **Initial issues**

**2.** **Combining threading and multiprocessing cases**