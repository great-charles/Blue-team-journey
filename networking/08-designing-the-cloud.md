# Designing the cloud

## VPC (Virtual Private Cloud)
My own private, isolated network inside a public cloud. I control what can enter, what can leave, and which parts can reach the internet. Street story: the cloud is the city, the VPC is my gated estate.

## Security group
A set of firewall rules that decides which traffic can enter or leave a cloud resource. Everything is blocked by default, and I open only what's needed. Opening port 22 (SSH, Secure Shell) to the whole internet is risky, because attackers constantly try to guess logins. Allow it only from trusted IP addresses.

## VPC endpoint
A private route from my VPC to a cloud service, so the traffic stays inside the provider's network and doesn't cross the open internet.

## NFV (Network Function Virtualization)
Running network functions like firewalls and routers as software on virtual machines instead of as physical boxes.

## Blue team angle
Many cloud breaches come from misconfigurations: security group rules that are too open, or private things placed in a public section.
