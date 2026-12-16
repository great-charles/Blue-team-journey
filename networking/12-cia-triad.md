# The CIA triad

CIA stands for Confidentiality, Integrity, and Availability. They are the three goals of security.

| Letter | Meaning | Example of it failing |
|---|---|---|
| C | Confidentiality: only the right people can see the data | A data breach leaks customer records |
| I | Integrity: the data has not been altered | An attacker changes numbers in financial records |
| A | Availability: systems and data are accessible when needed | Ransomware locks files, or a DoS (Denial of Service) attack takes a site offline |

Street story: a locked door (confidentiality), a seal on important documents (integrity), and a door that opens when needed (availability).

## Ransomware
Ransomware mainly attacks availability, because files are locked. It often attacks confidentiality too, when attackers steal data and threaten to publish it.

## Related idea
Authentication, proving who someone is, is not part of the CIA triad. It is part of AAA (Authentication, Authorization, and Accounting), which comes later in the security videos.

## What is "traffic"?
Traffic is the data moving across a network, all the packets going back and forth. Inbound traffic comes into a network, outbound traffic goes out.

## Blue team angle
When I read an alert, I ask: is this about someone seeing data (C), changing it (I), or taking it away (A)?
