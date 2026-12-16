# ICMP (Internet Control Message Protocol), ping, and traceroute

## What ICMP is
ICMP carries status and error messages for IP (Internet Protocol). It works at layer 3 (Network) of the OSI (Open Systems Interconnection) model. It does not carry user data like web pages or email.

## Ping
Ping checks whether a device is reachable.
- My device sends an echo request.
- If the target is alive, it sends back an echo reply.

Command: ping -c 4 google.com (-c 4 sends 4 pings, then stops)

### Reading the output
- icmp_seq: the number of each ping
- ttl: the TTL (Time To Live) left on the reply
- time: the round trip time in milliseconds (ms)
- packet loss: how many requests got no reply (0% is good)

### My results
- Gateway (172.20.160.1): about 1 ms, ttl=128. It is one hop away, so it answers very fast.
- google.com: about 200 ms, ttl=109. It is far away, through many routers, so it is slower.

## Traceroute
Traceroute shows every router (hop) between me and a destination, one router per line.

### How it works
1. It sends a packet with TTL 1. The first router reduces it to 0, drops it, and replies with an ICMP "Time Exceeded" message that includes its address.
2. It sends a packet with TTL 2, then 3, then 4, and so on. Each packet travels one router further before it dies.
3. The router where each packet dies replies with its address.
4. It stops when the destination answers.

The replies, in order, give the full route.

Command: traceroute google.com (Windows: tracert google.com)

### Reading the output
- Each line is one hop, with the router's address and three round trip times (three probes are sent per hop).
- * * * means that hop did not reply. Often a firewall or the router's settings block the reply. It is usually not a problem, because the trace carries on past it.
- Two addresses on one line means the route split across more than one path.
- Times can go down from one hop to the next. Routers often answer traceroute probes slowly, so the times are not a smooth climb.

Linux traceroute uses UDP (User Datagram Protocol) probes by default. Windows tracert uses ICMP.

### My results
My traceroute to google.com took 13 hops.
- Hop 1: my own PC acting as the gateway (172.20.160.1)
- Hops 2 to 7: private 10.x.x.x addresses, inside my internet provider's network
- Hops 8 to 10: * * * (no reply, but the trace carried on)
- Hops 11 and 12: public addresses, out on the wider internet
- Hop 13: Google

## Blue team angle
- Attackers use ping sweeps to find which devices are alive, so defenders watch for floods of pings.
- Traceroute shows where traffic slows down or stops, and helps map the path.
- Many networks limit ICMP for these reasons.
