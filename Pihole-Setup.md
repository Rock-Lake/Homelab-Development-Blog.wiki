# Overview

Now that we've setup our [Proxmox VE](https://github.com/Rock-Lake/Homelab-Development-Blog/wiki/Setting-Up-Proxmox-Virtual-Environment), let's run an ad-blocker that will block any ads running on our network. 

For that, I chose [pi-hole](https://pi-hole.net), since it has an ad-blocker, DNS resolver, and even work as a DHCP server.

# Prerequisites

Before we can setup Pi-Hole, we require the following:

- A decently fast internet connection

- A static IP address (Reserved DHCP also works)

- A Linux container template or virtual machine image

# Setup

1. on the Proxmox Web GUI, Click the proxmox node ➡️ `local` linux volume ➡️ CT Images.
2. 