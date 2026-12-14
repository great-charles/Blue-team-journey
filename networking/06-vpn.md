# VPN (Virtual Private Network)

## What it is
An encrypted tunnel across a public network. Anyone watching in the middle can't read what's inside, they only see scrambled data.

## Why people use it
- Privacy and protection on public networks
- Safely reaching a company network from outside
- Reaching servers that aren't available from their own network or country

## Types
- Client-to-site: one device connects into a company (private) network.
- Site-to-site: two whole networks are joined through a tunnel. They stay separate networks, but devices on both can reach each other.

## Full tunnel vs split tunnel
- Full tunnel: all traffic goes through the VPN. The company can inspect everything before it goes out or comes in.
- Split tunnel: only traffic meant for the company goes through the VPN. The rest goes straight to the internet, without the company checking it.

## Blue team angle
Full tunnel gives defenders more visibility. Split tunnel gives less, because the company only sees the company-bound traffic. VPN logins from unusual countries or at odd hours are a classic alert.


## CDN (Content Delivery Network)
A network of servers around the world that keep copies of a website's content (images, videos, page files). Users get the content from a server close to them. It makes pages load faster and reduces the load on the main server. It works like DNS caching: a saved copy kept closer, so the original isn't needed every time.

## QoS (Quality of Service)
Gives important, time-sensitive traffic, like voice and video calls, priority over less urgent traffic, like downloads, when the network is busy.

## Memory story
- CDN: branches of the shop in every town
- QoS: the ambulance gets through traffic first
