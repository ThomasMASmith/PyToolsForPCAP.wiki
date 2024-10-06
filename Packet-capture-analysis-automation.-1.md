# Analyzing syn flood attacks in packet captures using Python

## Setup

### 1. Staging

**1.1**

What you will need:
* Host machine
* Attacker machine
  * A method to flood the host machine with syn packets - I'll be using hping3.

**1.2**

I am using two machines: one is hosting an apache server with a static webpage, and the other is initiating the attack. A firewall rule is added to allow traffic over port 80 from the attacking machine to the host:

`ufw allow proto tcp from 10.0.0.200 to any port 80`


