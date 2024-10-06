# Analyzing syn flood attacks in packet captures using Python

## Setup

### 1. Capturing packets

**1.1** **Staging**

What you will need:
* Host machine (10.0.0.151)
  * A method to capturing packets - I'll be using tcpdump.
  * An open port or firewall rule to allow traffic.
* Attacker machine (10.0.0.200)
  * A method to flood the host machine with syn packets - I'll be using hping3.
* A python environment
  * I am using the host machine for this purpose.
  * scapy library installed 

**1.2** **Execution**

I am using two physical machines: one is hosting an apache server with a static webpage, and the other is initiating the attack. A firewall rule is added to allow traffic over port 80 from the attacking machine to the host:

`ufw allow proto tcp from 10.0.0.200 to any port 80`

After starting apache, the host is ready to collect the packet capture - tcpdump requires only one line:

`tcpdump -w synflood.pcap`

Now that the host is capturing packets, we'll issue our syn flood from the attacker machine:

`hping3 -S --flood - p 80 10.0.0.151`

![Screenshot from 2024-10-05 22-11-47](https://github.com/user-attachments/assets/f98f0210-223e-4a89-a23d-df247e2e5e05)

After issuing the SYN flood for a sufficient amount of time, we can cancel the execution on the attacker machine, and stop the packet capture on the host machine

**1.3** **Taking a sample**

It may be advisable to limit how long you run the flood for - over 4 million packets will be a bit tough to process. The packet capture for this run is 260MB. We can cut this down easily with wireshark:


![markpackets](https://github.com/user-attachments/assets/43a2032e-744a-42bb-8ef7-1ec54144a94c)

By selecting the first packet, then scrolling down to packet 1000, then clicking the 1000th packet while pressing shift, we can select the first 1000 packets. Press ctrl + m to mark these packets.

![Screenshot from 2024-10-05 22-21-19](https://github.com/user-attachments/assets/494772c7-dea9-4171-90bc-702d0acea151)

When exporting, select 'Marked packets only'.

### 2. Analyzing the sample

Using the scapy library, we can analyze the packet capture sample to assess a potential attack. At the most basic level, we want to verify two things to be sure that a SYN flood attack is taking place:
* An excessive amount of SYN requests targeting the host
* The SYN requests go unanswered, leaving a half open connection

This is easily done with just a few simple lines found [here](https://github.com/ThomasMASmith/PyToolsForPCAP/blob/main/pcapanalysisV1.py).
 
![Screenshot from 2024-10-05 22-46-29](https://github.com/user-attachments/assets/6b7f2f0a-86ee-415c-b642-36969f50eeb8)

By looking at the simple output we can see an excess amount of SYN request packets, and an equal number of SYNACK packets. These two numbers alone confirm that a SYN flood has taken place.

So now that we have a proof of concept let's rectify the following:
1. This script is painfully non-performant, it would take approximately 14 minutes to process the entire 4 million packet capture.
2. The packet capture is relatively sterile: The host machine was not communicating with other services.

[PART 2](https://github.com/ThomasMASmith/PyToolsForPCAP/wiki/Packet-capture-analysis-automation-PT2)




