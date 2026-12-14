# TCP and UDP

## TCP (Transmission Control Protocol)
A careful, slower way of delivering data. The two devices must agree to talk first, which is the three-way handshake:
1. SYN: "I'd like to start a connection."
2. SYN-ACK: "Okay, I'm ready too."
3. ACK: "Confirmed." Data can now flow.

Every piece of data is confirmed, and anything missing is sent again. Used for websites, email, SSH, and file downloads.

## UDP (User Datagram Protocol)
A fast way of delivering data. There is no handshake, and it doesn't check whether data arrived. Used for video calls, live streaming, and online games. DNS lookups mostly use it too.

## Which one to use
- Live video call: UDP, because speed matters more than perfection.
- Downloading a file: TCP, because nothing can be missing.

## In short
TCP is reliable but slower. UDP is fast but doesn't check.
