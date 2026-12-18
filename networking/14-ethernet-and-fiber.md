# Ethernet standards and optical fiber

## Ethernet (802.3)
Ethernet is the standard for wired networks. It is defined by the IEEE (Institute of Electrical and Electronics Engineers) as 802.3. Because every maker follows it, any Ethernet device can talk to any other. When faster technology is invented, the IEEE writes a new version, so Ethernet gets faster over time while still working with older devices.

| | Wireless | Wired |
|---|---|---|
| Standard number | 802.11 | 802.3 |
| Everyday name | Wi-Fi | Ethernet |
| OSI (Open Systems Interconnection) layers | 1 and 2 | 1 and 2 |

Memory trick: 802.3 is wired, 802.11 is wireless.

## Reading an Ethernet name
Example: 1000BASE-T

| Part | Meaning |
|---|---|
| 1000 | Speed: 1000 Mbps (megabits per second), which is 1 Gbps (gigabit per second) |
| BASE | Baseband: the cable carries one signal at a time (the same in every name) |
| T | Twisted-pair copper cable |

Network speeds are in bits (lowercase b). File sizes are in bytes (capital B). There are 8 bits in 1 byte.

Other examples: 100BASE-T is 100 Mbps. 10GBASE-T is 10 Gbps.

## Optical fiber
Fiber sends data as pulses of light through very thin strands of glass. Copper is the other kind of cable, and it carries electricity.

Why it is used:
- It goes longer distances, because light signals fade much less than electrical ones
- It is faster
- It is not affected by electrical interference

### Multimode vs single-mode
| | Multimode | Single-mode |
|---|---|---|
| Light paths | Many light paths at once, in a wider strand | One clean light path, in a very thin strand |
| Distance | Short: inside a building or campus | Long: many kilometres, between cities |
| Cost | Cheaper | More expensive |

Over a long distance the many light paths in multimode drift apart and blur the signal. Single-mode keeps one path sharp.

Street story: multimode is a wide road where many cars travel side by side but get tangled over a long distance. Single-mode is a narrow tunnel where one car goes through cleanly.

## Blue team angle
- Fiber does not leak electrical signals like copper can, so it is harder to eavesdrop on. It can still be tapped with the right equipment, so sensitive links still need encryption.
- Ethernet frames are the layer 2 pieces of data a switch handles. In Wireshark, an Ethernet layer appears at the bottom of each packet.

## Memory lines
- 802.3 = Ethernet (wired). 802.11 = Wi-Fi (wireless).
- In 1000BASE-T: 1000 is speed, T is twisted-pair copper.
- Fiber = light through glass. Copper = electricity through metal.
- Multimode = short distance. Single-mode = long distance.
