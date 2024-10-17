# V2 Script Changes

### Library changes 

**1.** **Scapy to dpkt**  
Perhaps the most impactful aspect of the changes is using dpkt instead of Scapy - this is due to a few reasons:
1. Scapy handles layer traversal automatically - which is good to slim down on lines of code and make it more readable, but it also introduces complexity that analyzing a pcap of a larger size could do without. dpkt will require manual traversal, it's not the biggest deal, but checks will need to be introduced each time you want to traverse a layer.

2. dpkt handles packets as a bytestream, where as scapy handles packets at a higher level of abstraction - there are specific layers in a packet that are handled as python objects. 

**2.** **Introducing PCAPParallel**

### Considerations

**1.** **Limitations**

**2.** **Duration comparisons**

### Parallel processing

**1.** **Initial issues**

**2.** **Combining threading and multiprocessing cases**