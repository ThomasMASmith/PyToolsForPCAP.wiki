# Analyzing syn flood attacks in packet captures using Python

## Setup

### 1. Staging

**1.1**

What you will need:
* Host machine (10.0.0.151)
  * A method to capturing packets - I'll be using tcpdump.
  * An open port or firewall rule to allow traffic.
* Attacker machine (10.0.0.200)
  * A method to flood the host machine with syn packets - I'll be using hping3.
* A python environment
  * I am using the host machine for this purpose.

**1.2**

I am using two physical machines: one is hosting an apache server with a static webpage, and the other is initiating the attack. A firewall rule is added to allow traffic over port 80 from the attacking machine to the host:

`ufw allow proto tcp from 10.0.0.200 to any port 80`

After starting apache, the host is ready to collect the packet capture - tcpdump requires only one line:

`tcpdump -w synflood.pcap`

Now that the host is capturing packets, we'll issue our syn flood from the attacker machine:

`hping3 -S --flood - p 80 10.0.0.151`

![synfloodsend](https://github.com/user-attachments/assets/6a28c6ee-7696-4bd1-b0a2-c99d08559b88)

