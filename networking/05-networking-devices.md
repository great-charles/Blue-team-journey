# Networking devices

## Switch
Connects multiple devices inside one network. It works at layer 2 (Data Link) of the OSI (Open Systems Interconnection) model. It learns each device's MAC (Media Access Control) address, a unique hardware ID on its network card, and sends data only to the right device.

## Router
Connects different networks together. It works at layer 3 (Network) of the OSI model and uses IP (Internet Protocol) addresses to choose where data goes. A home router also holds the public IP address and acts as the gateway, the exit from my network.

## Firewall
A device or software that allows or blocks network traffic based on rules. Rules can be based on:
- IP address
- Port number
- Direction of traffic (coming in or going out)

Example: allow port 443 (HTTPS, HyperText Transfer Protocol Secure) into the network, but block port 22 (SSH, Secure Shell).

A firewall can be hardware (a physical box at the edge of a network) or software (a program on one computer).

## Access point (AP)
Lets wireless (Wi-Fi) devices join a wired network. It connects by cable to a switch or router and broadcasts a Wi-Fi signal. It works at layer 2 of the OSI model.

## Quick summary
| Device | Job | OSI layer |
|---|---|---|
| Switch | Connects devices inside one network | 2 |
| Router | Connects different networks | 3 |
| Firewall | Allows or blocks traffic using rules | 3 to 7 |
| Access point | Lets Wi-Fi devices join the wired network | 2 |

## Memory story
- Switch: the street
- Router: the road between streets
- Firewall: the security guard at the gate
- Access point: the wireless doorway
