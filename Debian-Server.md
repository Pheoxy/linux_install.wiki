# Boot

We are using Debain 9 Strech Net Install ISO:

[https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-9.0.0-amd64-netinst.iso](https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-9.0.0-amd64-netinst.iso)

And then copy to a fat32 USB these drivers:

`firmware-realtek` - [https://packages.debian.org/stretch/all/firmware-realtek/download](https://packages.debian.org/stretch/all/firmware-realtek/download)

`firmware-misc-nonfree` - [https://packages.debian.org/stretch/all/firmware-misc-nonfree/download](https://packages.debian.org/stretch/all/firmware-misc-nonfree/download)

# Install Preparation

## Keyboard/Timezone Setup

We have to set the country and keyboard layout. Then we have to install some Network Hardware Drivers, by inserting the driver USB and selecting `OK`.

# Install Base
## System

### Hostname

Type Hostname:

`pheoxyNAS`

Domain:

`local`

### Select update servers

First we need to select the country and then state closest to your location to get better update speeds:

Country:

`Australia`

State:

`Western Australia`

### Install system

This can take awhile to get started while it installs the base system.

Then we have software selection, only select `SSH server`.

Now we wait for the install to finsh, it should say `Installation Complete`.

Hit `continue` to reboot.

### Create Swap
Create `SWAP` file:

`dd if=/dev/zero of=/swapfile bs=1M count=1024`

`chmod 600 /swapfile`

`mkswap /swapfile`

`nano /etc/fstab`

Add this to the bottom:

```
# Swap file
/swapfile       none    swap    sw      0       0
```


### Add User Admin

Login as `root`:

`su`

Enter `root` password.

Install `sudo`:

`apt update && apt install sudo`

Add user to `sudo` group:

`adduser pheoxy sudo`


### Set Repos

First do a quick update:

`sudo apt update`

Install depencies:

```
sudo apt install \
     apt-transport-https \
     ca-certificates \
     curl \
     gnupg2 \
     software-properties-common
```

Add Docker’s official GPG key:

`curl -fsSL https://download.docker.com/linux/debian/gpg | sudo apt-key add -`

Verify that the key ID is `9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88`:

`sudo apt-key fingerprint 0EBFCD88`

```
pub   4096R/0EBFCD88 2017-02-22
      Key fingerprint = 9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88
uid                  Docker Release (CE deb) <docker@docker.com>
sub   4096R/F273FCD8 2017-02-22
```

Add proxmox GPG key:

`sudo wget http://download.proxmox.com/debian/proxmox-ve-release-5.x.gpg -O /etc/apt/trusted.gpg.d/proxmox-ve-release-5.x.gpg`

`sudo nano /etc/apt/sources.list`

```
#------------------------------------------------------------------------------#
#                   OFFICIAL DEBIAN REPOS                    
#------------------------------------------------------------------------------#

###### Debian Main Repos
deb http://deb.debian.org/debian/ stable main contrib non-free
deb-src http://deb.debian.org/debian/ stable main contrib non-free

deb http://deb.debian.org/debian/ stable-updates main contrib non-free
deb-src http://deb.debian.org/debian/ stable-updates main contrib non-free

deb http://deb.debian.org/debian-security stable/updates main
deb-src http://deb.debian.org/debian-security stable/updates main

deb http://ftp.debian.org/debian stretch-backports main
deb-src http://ftp.debian.org/debian stretch-backports main

#------------------------------------------------------------------------------#
#                      UNOFFICIAL  REPOS                       
#------------------------------------------------------------------------------#

###### 3rd Party Binary Repos
###Docker
deb [arch=amd64] https://download.docker.com/linux/debian stretch stable

###Proxmox
#deb [arch=amd64] #http://download.proxmox.com/debian stretch pve-no-subscription

```

### Docker

`sudo apt install docker-ce`

<!-- ### Proxmox

Fix hostnames:

```
127.0.0.1       localhost
127.0.1.1       pheoxyNAS-test.local    pheoxyNAS-test

# The following lines are desirable for IPv6 capable hosts
::1     localhost ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters

```

Edit to:

```
127.0.0.1       localhost.localdomain localhost
192.168.15.77   prox4m1.proxmox.com prox4m1 pvelocalhost
127.0.1.1       pheoxyNAS-test.local    pheoxyNAS-test

# The following lines are desirable for IPv6 capable hosts
::1     localhost ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```

Login as `root`:

`su`

Ignore the missing text on next command:

`apt update && apt dist-upgrade`

`apt install proxmox-ve postfix open-iscsi`

`apt remove os-prober`

Reboot and then:

`sudo apt remove linux-image-amd64 linux-image-4.9.0-3-amd64`

`sudo update-grub`

Then go to:

`https://youripaddress:8006` -->


# Additonal Software
### Set bashrc
Just some color for less confusion:

`nano ~/.bashrc`

```
#
# ~/.bashrc
#

# If not running interactively, don't do anything
[[ $- != *i* ]] && return

alias ls='ls --color=auto'
PS1='\[\033[38;5;10m\]\u@\h\[$(tput sgr0)\]\[\033[38;5;15m\]:[\W]: \\$ \[$(tput sgr0)\]'
```
