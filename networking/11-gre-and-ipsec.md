# GRE (Generic Routing Encapsulation) and IPsec (Internet Protocol Security)

## Encapsulation
Encapsulation means wrapping: putting one packet inside another.

## GRE
GRE wraps one packet inside another packet to make a tunnel between two points. It does not encrypt, so anyone who can see the traffic could read what is inside.

Street story: my parcel goes inside a bigger box with a different address label. The big box is delivered to the other end, where it is opened.

## IPsec
IPsec is a set of rules that adds security to IP (Internet Protocol) packets. It works at layer 3 (Network) of the OSI (Open Systems Interconnection) model, so it protects traffic whatever application sends it.

Three protections:
- Confidentiality: the data is encrypted, so nobody in the middle can read it
- Integrity: the data cannot be changed on the way without it being noticed
- Authentication: I can be sure who sent it

Two parts to recognise:
- AH (Authentication Header): proves who sent the packet and that it was not changed, but does not encrypt
- ESP (Encapsulating Security Payload): encrypts and authenticates

## GRE vs IPsec
- GRE wraps only. It makes a tunnel but adds no security.
- IPsec adds the security: encryption, integrity, and authentication.
- VPNs (Virtual Private Networks) very often use IPsec to build their encrypted tunnels.
- Together: GRE for the wrapping, IPsec for the protection.

## Blue team angle
IPsec traffic is scrambled, so defenders cannot inspect what is inside. An attacker who gets into a tunnel can hide traffic in it, so defenders watch the tunnel's endpoints and behaviour.
