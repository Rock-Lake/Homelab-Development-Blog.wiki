# Overview
In this wiki page, we will walkthrough the installation and configuration of a [Proxmox Virtual Environment](https://www.proxmox.com/en/products/proxmox-virtual-environment/overview) local server.

# Prerequisites

Before we begin, you will require the following items:

## Hardware Requirements

A computer that has:

- Intel 64 or AMD64 Processor with Intel VT/AMD-V CPU flag.

- Minimum 2 GB  RAM for OS and Proxmox VE services. Plus designated memory for guests. 

- Fast and redundant storage, best results with SSD disks.

- Ethernet Port(NIC) 

- Cat5 Ethernet Cable

- A thumb drive with 8GB of storage
## Software Requirements

- A bootable USB media creation tool such as [Rufus](https://rufus.ie/en/#download), [Balena Etcher](https://etcher.balena.io/#download-etcher), or [Ventoy](https://www.ventoy.net/en/download.html)

- A download of [Proxmox Virtual Environment ISO](https://www.proxmox.com/en/downloads/proxmox-virtual-environment/iso)
# Setup
## Preparing the Installation Media

1. Download [Rufus](https://rufus.ie/en/#download) USB media creation tool, and [Proxmox Virtual Environment ISO](https://www.proxmox.com/en/downloads/proxmox-virtual-environment/iso)

2. Install Rufus on your computer.

3. Open Rufus from the Start menu or desktop icon.

<img width="573" height="788" alt="Screenshot 2026-05-10 104814" src="https://github.com/user-attachments/assets/cd7ac12a-54c9-4c2f-afad-8ca9023ecc00" />

4. Plug your thumb drive to your computer and choose the drive from the list of Devices.

5. Click SELECT and choose the Proxmox VE ISO from your directory.

6. Confirm the ISOHybrid image Detected by pressing OK and click START.

7. Wait until the Proxmox installation media is created, then click CLOSE.

## Installing Proxmox VE

### Configuring Boot Order
1. Safely remove the proxmox ve installation media, and plug the thumb drive into the computer.

2. Turn on the computer and go to BIOS by pressing either `ESC`, `F2`, `F10`, `Del`, or `F12`.

3. Go to the BIOS Boot settings and change the boot order to the Proxmox thumb drive.

<img width="960" height="600" alt="VirtualBox_Proxmox_10_05_2026_12_57_00" src="https://github.com/user-attachments/assets/354a3810-8a99-43d6-bad0-0e2ec9931dfe" />

4. Save and Exit by pressing `Esc` and wait for the proxmox VE installer to load.

<img width="768" height="576" alt="VirtualBox_Proxmox_09_05_2026_13_03_17" src="https://github.com/user-attachments/assets/3e9a0920-d4aa-4732-93f5-b2261cb1f4bf" />

### Starting Installation
5. Use the arrow keys to move to `Install Proxmox VE (Graphical)` and press `Enter`.

6. Wait until the graphical installer loads.

<img width="960" height="600" alt="VirtualBox_Proxmox_09_05_2026_13_06_10" src="https://github.com/user-attachments/assets/b3c176ef-f98a-4d6c-86fd-5cc039e6beae" />

7. Read and Agree to the End User License Agreement(EULA)

<img width="960" height="600" alt="VirtualBox_Proxmox_09_05_2026_13_08_42" src="https://github.com/user-attachments/assets/ab537bea-1d5c-49df-b3ff-ed9ab2f9a31e" />

### Choosing Install location
> ⚠️ **Proxmox requires the entire hard disk rather than a partition, so if you are attempting to dual boot Proxmox VE or install it on a partitioned hard disk, backup your files from the computer's hard disk.**

8.Choose the Hard disk to be installed then click next.

<img width="960" height="600" alt="VirtualBox_Proxmox_09_05_2026_13_09_01" src="https://github.com/user-attachments/assets/fe322b1e-3a5f-42dc-860f-e6123dc34abb" />

### Choosing Datetime, password and email
9. Choose the Country, Time zone and keyboard layout and click `Next`.

<img width="960" height="600" alt="VirtualBox_Proxmox_09_05_2026_13_09_26" src="https://github.com/user-attachments/assets/9d386fa6-1175-4f45-b449-b459d68b3e03" />

10. Type the password, confirm the password, and write a valid email for Proxmox VE to send you important notifications.

<img width="960" height="600" alt="VirtualBox_Proxmox_09_05_2026_13_10_05" src="https://github.com/user-attachments/assets/8a27cb36-b4f9-4c81-9448-b4bdc2f1483e" />

### Configuring Management Interface
11. Choose the interface that you will use to manage the computer with proxmox VE. For me, I chose the Ethernet interface `enp0s3`.

<img width="960" height="600" alt="VirtualBox_Proxmox_09_05_2026_13_11_18" src="https://github.com/user-attachments/assets/58aeaaba-ad29-44fe-aaa3-7e771513d295" />

12. Type the Fully Qualified Domain Name (FQDN), i.e, the address that you will use to access the proxmox VE from the internet if it's connected to it.

13. Type the IP address for Proxmox VE web interface, Gateway IP for connecting to the internet, and the DNS server to resolve web addresses to IP address.

> ⚠️ If you are using a router to connect your proxmox VE computer to the network, then reserve the IP address you added into the DHCP reserved list on the router's management interface.

14. Confirm your choices in the summary page. If there is any discrepancies, Go back to the correct step and change your choices.

<img width="960" height="600" alt="VirtualBox_Proxmox_09_05_2026_13_12_02" src="https://github.com/user-attachments/assets/4417fbe0-2f63-4ba9-a46e-367d5cb24f6a" />

15. Wait until installation is complete. When done, the computer will reboot automatically, unless you disable `Automatically reboot after successful installation`.

<img width="960" height="600" alt="VirtualBox_Proxmox_09_05_2026_13_12_23" src="https://github.com/user-attachments/assets/81fd30c5-f490-41e1-ab30-3553259d45b1" />

16. Unplug the thumb drive before it reboots.

## Starting up Proxmox VE

1. Plug the Ethernet cable into the proxmox VE computer and the other end into the router Ethernet Port.

2. Turn on the Proxmox computer and wait for it to load the login terminal.

<img width="768" height="576" alt="VirtualBox_Proxmox_09_05_2026_13_19_44" src="https://github.com/user-attachments/assets/a9fba7d9-101e-4dcb-90b7-7e328a7096f3" />

3. On the login screen type the following:

<img width="960" height="600" alt="VirtualBox_Proxmox_09_05_2026_13_21_27" src="https://github.com/user-attachments/assets/f9a578cc-5039-4d3b-8ee2-1b2683305c27" />

> `Proxmox login:` root

> `Password:` your password

4. Now we can access the Web GUI from out client computer. Move to your client computer and connect it to the same network as the proxmox VE computer.

5. Open your browser and type the IP address of the Proxmox VE and port 8006, example: `192.168.1.2:8006` 

4. Let's check the internet connectivity with `ping -c 4 8.8.8.8`

<img width="741" height="242" alt="Screenshot 2026-05-10 193813" src="https://github.com/user-attachments/assets/d7f452a9-05b6-4bc3-9b37-6c2df62f9a28" />

6. We need to update and upgrade the system with `apt update && apt upgrade -y`