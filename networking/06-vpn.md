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
