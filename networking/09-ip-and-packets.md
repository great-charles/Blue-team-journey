# IP (Internet Protocol) and packets

## What IP does
IP is the set of rules for moving data between addresses across networks. It works at layer 3 (Network) of the OSI (Open Systems Interconnection) model.

## Packets
A packet is a small piece of data sent across a network. Data is split into packets so they travel efficiently, can take different routes, and only damaged pieces need to be resent.

Each packet has two parts:
- Header: the label, with the source IP address, the destination IP address, and the TTL (Time To Live)
- Payload: the actual data being carried

## Source and destination
- Source IP address: who sent the packet
- Destination IP address: where it is going
Routers read these addresses to decide where to send the packet next.

## Best effort
IP only sends the packet toward its destination. It does not do a handshake and does not check that the packet arrived. Reliability comes from TCP (Transmission Control Protocol) at the layer above. IP finds the way, TCP makes sure it arrives.

## TTL in an IP packet
TTL is a hop limit. Every router the packet passes through reduces it by 1. When it reaches 0, the packet is dropped, so lost packets do not travel forever.

This is different from DNS (Domain Name System) TTL, which is how long a saved DNS answer can be kept.

## Blue team angle
Source and destination IP addresses are the first things to read in a log or a Wireshark capture. A packet with an odd TTL can hint at where it really came from.

ICMP (Internet Control Message Protocol) carries status and error messages for IP. It doesn't carry user data like web pages or email. Ping sends an echo request, and a live device sends back an echo reply. Traceroute uses ICMP and TTL (Time To Live) to show each router on the path.
