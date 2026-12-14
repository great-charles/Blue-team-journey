# Networking basics

## Network
A network is two or more devices connected together for the purpose of sharing information.

## Switch vs router
A switch connects multiple devices inside one network. A router connects different networks together.

## IP address
An IP address is an address allocated to a device on a network. It tells data where to go. An IPv4 address has four numbers separated by dots, and each number is called an octet.

## Private vs public IP
Private IPs live inside a network, on devices like laptops, PCs and phones. The internet cannot see them. The private ranges are:
- 10.0.0.0
- 172.16.0.0 to 172.31.0.0
- 192.168.0.0

Public IPs are addresses the internet can see. They are assigned by an ISP (like MTN, Glo, or Airtel) and held by the router.

## Gateway
A gateway is the exit route a device uses to reach a network outside its own.

## DNS (Domain Name System)
DNS translates a name into an IP address. When I type google.com, my computer sends a DNS query to a DNS server, asking for the IP address of google.com. The server sends back a DNS response with the IP address, and then the webpage loads.

## Caching
Caching is like a memory box. The computer saves recent DNS answers so it doesn't have to ask again, which makes browsing faster. Saved answers expire after a set time (TTL) because IP addresses can change.

TTL (Time To Live) is how long a computer may keep a saved DNS answer. When it reaches 0, the saved copy expires, and the next visit triggers a new DNS query
