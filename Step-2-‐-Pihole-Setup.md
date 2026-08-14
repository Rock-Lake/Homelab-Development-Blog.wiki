# Overview

Now that we've setup our [Proxmox VE](https://github.com/Rock-Lake/Homelab-Development-Blog/wiki/Setting-Up-Proxmox-Virtual-Environment), let's run an ad-blocker that will block any ads running on our network. 

For that, I chose [pi-hole](https://pi-hole.net), since it has an ad-blocker, DNS resolver, and even work as a DHCP server.

# Prerequisites

Before we can setup Pi-Hole, we require the following:

- A decently fast internet connection

- A static IP address (Reserved DHCP also works)

- A Linux container template or virtual machine image

# Setup

## Creating LXC Container

1. On the Proxmox Web GUI, Click the `proxmox` node ▶️  `local` linux volume ▶️  `CT Templates`.


2.  On the CT Templates page, Click `Templates` then choose `debian-13-standard` and click `Download`. This will download a Debian 13 Trixie LXC Container from Proxmox official servers.

3. When download is complete, close the task window, then click `Create CT`.

4. Use the following configurations:
```
# General
node: proxmox
CT ID: auto
hostname: pihole
Password: add your own
Confirm Password: add your own
Tags: ad-blocker

# Template
Storage: local
Template: debian-13-standard

# Disks
rootfs:
    storage: local-lvm
    disk size: 2 GB

# CPU
Cores: 1

# Memory
Memory: 512MB

# Network
IPV4: Static
IPV4/CIDR: your reserved IP/24
Gateway: your router's IP

#DNS: use the host settings
```
## Starting Pi-Hole Container

5. After the container has been created, click the pihole container on the sidebar, then click `>_Console`.

6. On the console login using the following credentials:
```
pihole login: root
password: yourpassword
```

## Updating Packages

7. Let's update the system with `apt update && apt upgrade -y`.

8. Let's install some utility packages:
```
apt install sudo curl mc gnupg2 jq
```
9. After updating, let's install Pi-Hole using their automated install.
```
curl -sSL https://install.pi-hole.net | bash
```
> ⚠️ 