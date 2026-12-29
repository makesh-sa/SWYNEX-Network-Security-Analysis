# Network Security Analysis Report

##  Introduction

As part of Task 2 of my cybersecurity internship, I performed a basic network traffic analysis using Wireshark.

The main purpose of this activity was to understand how network communication works, identify commonly used protocols, and check for any unusual activity in the captured traffic.

I performed this exercise using my own computer and normal internet activity.

##  Tools Used

- Wireshark – For capturing and analysing network packets.
- Web Browser – To generate normal internet traffic.
- Command Prompt / Terminal – To perform network connectivity tests.

##  Practical Work

First, I opened Wireshark and selected my active network interface to start capturing traffic.

After starting the capture, I browsed a few websites and generated some network activity. I also performed a ping test to check network connectivity.

Once enough packets were collected, I stopped the capture and started examining the traffic using Wireshark display filters.

##  Protocols Identified

During the analysis, I used different display filters to examine network protocols.

**DNS:** Used to identify domain name lookup requests made by my computer.

**TCP:** Helped me understand how devices establish and maintain network connections.

**TLS:** Used to identify encrypted network communication.

**ICMP:** Used to examine ping requests and replies during connectivity testing.

**ARP:** Helped me understand how devices identify other devices on a local network.

##  Security Observations

I examined the captured packets to understand normal network behaviour and look for possible security concerns.

The following observations were made:

- DNS requests and responses were examined.
- TCP connections were checked for unusual behaviour.
- TLS traffic was identified as encrypted communication.
- ICMP packets were examined to understand connectivity.
- ARP packets were reviewed to understand local network communication.


##  Potential Security Concerns

While analysing network traffic, I learned that certain patterns may require further investigation.


- Repeated or unusual DNS requests.
- Unexpected connections to unknown destinations.
- Excessive TCP retransmissions.
- Unusual ARP activity within a local network.

These patterns do not automatically indicate an attack, but they can be useful indicators during security monitoring.

##  What I Learned

Through this practical exercise, I gained a better understanding of:

- How to capture network traffic using Wireshark.
- How to identify common network protocols.
- How to use display filters.
- How to examine packet details.
- How network traffic can be monitored for potential security issues.

##  Conclusion

This task gave me practical experience with Wireshark and basic defensive network traffic analysis.

I was able to capture traffic from my own computer, identify different protocols, and understand how network communication can be examined for possible security concerns.

It was a useful learning experience and helped me improve my basic knowledge of network security and defensive analysis.

