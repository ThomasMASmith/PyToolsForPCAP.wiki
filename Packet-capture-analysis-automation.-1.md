# Analyzing syn flood attacks in packet captures using Python

## Setup

### 1. Staging

**1.1 **

I am using two machines: one is hosting an apache server with a static webpage, and the other is initiating the attack. A firewall rule is added to allow traffic over port 80 from the attacking machine to the host:

`ufw allow any port 80 10.0.0.200`


