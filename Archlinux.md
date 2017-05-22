# Boot
First we need to check if you are using UEFI (Recommended):

`ls /sys/firmware/efi/efivars`

If no files are displayed, choose BIOS in the following Documentation. If your are trying to use UEFI but no files are displayed you need to format your USB to the `GPT` Partition Table before you Image/Burn the Archlinux ISO.

## BIOS
Boot from the Imaged USB in BIOS Mode and before it can auto boot quickly Press the `"TAB"` to edit
the boot sequence to allow for NVIDIA/Radeon boot or we will get a black screen and won't be able to continue.

Press the `"END"` key to get to the end of the line where you will see `quiet` displayed so we can add something to the boot sequence.

Type:

`nomodeset`

## UEFI
Boot from the Imaged USB in UEFI Mode and before it can auto boot quickly Press the `"E"` to edit
the boot sequence to allow for NVIDIA/Radeon boot or we will get a black screen and won't be able to continue.

Press the `"END"` key to get to the end of the line so we can add something to the boot sequence.

Type:

`nomodeset`

# Install Preparation
## SSH Setup
After boot assuming no errors, type:

`passwd`

We have to give the `root` user a password so we can SSH into the install enviroment.

After setting your password we now need to start the SSH service :

`systemctl start sshd.service`

If your using wifi you need to connect to your Wifi Network first:

`wifi-menu`

Type in and look for the `inet` entry that should corrospond with your LAN IP address's to find the IP Address of the Arch Install Computer:

`ip addr`

Use that IP address to SSH into the install enviroment and login with `root` and the password we set earlier.

First we need to check where connected to the internet:

`ping -c 3 archlinux.org`

## Timezone Setup
We also have to check the clock is set to your timezones time so update servers don't get confused:

To update the time:

`timedatectl set-ntp true`

Set the timezone accordingly:

`timedatectl set-timezone Australia/Perth`

To check:

`timedatectl status`

## BIOS
We have to find the disk we want to install to:

`lsblk`

### Partitioning
If your using BIOS:

`fdisk /dev/sda`

Now we want to create a DOS partition table (answer "y" for yes):

`o`

Now how much space have we got:

`p`

#### Make "/boot" partition
Create a boot partition (It is recommended to have a boot partition of 300M):

`n`

`p`

`1`

`"enter key"` Keep sectors next to each so we dont waist space.

`+300M`

Set bootable flag:

`a`

`1`

#### Make root "/" partition
Make root partition:

`n`

`p`

`2`

`"enter key"` Keep sectors next to each so we dont waist space.

`"enter key"` Use remaining space.

Print partitions to check:

`p`

Write Changes to disk and exit back to install terminal (answer "y" for yes):

`w`

#### Format and Mount Partitions
We need to format them to the right file type:

`mkfs.ext4 /dev/sda1`

`mkfs.ext4 /dev/sda2`

Now we need to mount them:

`mount /dev/sda2 /mnt`

`mkdir /mnt/boot`

`mount /dev/sda1 /mnt/boot`

#### Encryption
## UEFI
We have to find the disk we want to install to:

`lsblk`

### Partitioning
If your using UEFI:

`gdisk /dev/sda`

Now we want to create a GPT partition table (answer "y" for yes):

`o`

Now how much space have we got:

`p`

#### Make ESP "/boot" partition
Create a ESP boot partition (It is recommended to have a ESP partition of 512MiB):

`n`

`1`

`"enter key"` Keep sectors next to each so we dont waist space.`

`+300M`

`ef00`

#### Make root "/" partition
Make root partition:

`n`

`2`

`"enter key"` Keep sectors next to each so we dont waist space.

`"enter key"` Use remaining space.

`8304`

Print partitions to check:

`p`

Write Changes to disk and exit back to install terminal (answer "y" for yes):

`w`

#### Format and Mount Partitions
We need to format them to the right file type:

`mkfs.fat -F32 /dev/sda1`

`mkfs.ext4 /dev/sda2`

Now we need to mount them:

`mount /dev/sda2 /mnt`

`mkdir /mnt/boot`

`mount /dev/sda1 /mnt/boot`

#### Encryption

# Install Base
## System
### Select update servers
First we need to edit the mirrorlist to the closest location to get better update speeds:

`rm /etc/pacman.d/mirrorlist`

https://www.archlinux.org/mirrorlist/

Copy and paste the generated file and uncomment the servers:

`nano /etc/pacman.d/mirrorlist`

### Install base system
If you have a Intel CPU add `intel-ucode` to the end:

`pacstrap /mnt base base-devel openssh`

Generate the fstab so we can install a boot loader:

`genfstab -U /mnt >> /mnt/etc/fstab`

Check it in case of errors:

`nano /mnt/etc/fstab`

Install `intel-ucode` if you have a Intel CPU:

`pacstrap /mnt intel-ucode`

### CHROOT to finish the install
We need to chroot into the installed system:

`arch-chroot /mnt`

### Set timezone and language
We need to set the timezone again for the installed system now:

`ln -sf /usr/share/zoneinfo/Australia/Perth /etc/localtime`

Run the hardware clock to set time:

`hwclock --systohc`

Set the localizations:

`nano /etc/locale.gen`

Uncomment `en_AU.UTF-8 UTF-8`

`nano /etc/locale.conf`

type in `LANG=en_AU.UTF-8`

`locale-gen`

### Hostname
Create the Hostname for the system:

`nano /etc/hostname`

type in `pheoxy-desktop`

`nano /etc/hosts` 

And add your hostname:

`127.0.0.1	pheoxy-desktop.localdomain	pheoxy-desktop`

For example:

```
#
# /etc/hosts: static lookup table for host names
#

#<ip-address>   <hostname.domain.org>   <hostname>
127.0.0.1       localhost.localdomain   localhost
::1             localhost.localdomain   localhost
127.0.0.1       pheoxy-desktop.localdomain      pheoxy-desktop

# End of file
```

### Create Swap
Create `SWAP` file:

`dd if=/dev/zero of=/swapfile bs=1M count=1024`

`chmod 600 /swapfile`

`mkswap /swapfile`

`nano /etc/fstab`

Add this to the bottom:

`/swapfile none swap defaults 0 0`

### Setup Network Settings
Choose NetworkManager if using wifi.

#### Broadcom Wifi Card
If using broadcom drivers:

`pacman -Sy broadcom-wl-dkms`

In case on reboot later still no network you may need to blacklist other broadcom drivers, you can check by:

`lspci -k`

If your Wireless Card has:

`Kernel modules: bcma`

You need to blacklist these if using broadcom drivers:

`nano /etc/modprobe.d/blacklist.conf`

```
blacklist ssb
blacklist bcma
blacklist b43
blacklist brcmsmac
```

Reboot and check again:

`lspci -k`

It should now show and wireless will now be working:

```
Kernel driver in use: wl
Kernel modules: bcma, wl`
```

#### NetworkManager (WiFi)
First install it.

`pacman -Sy networkmanager wpa_supplicant`

Then enable the service:

`systemctl enable NetworkManager.service`

#### systemd-network (No WiFi)
Find ethernet interface name:

`ls /sys/class/net`

Network Configuration:

`/etc/systemd/network/50-wired.network`

Paste or type in:

```
[Match]
Name=eno1

[Network]
DHCP=ipv4
```

Enable network services:

`systemctl enable systemd-networkd.service`

`systemctl enable systemd-resolved.service`

## Boot
### BIOS
First we need to install `grub`:

`pacman -Sy grub`

Tell grub what hard drive to install to:

`grub-install --target=i386-pc /dev/sda`

Generate the main configuration file:

`grub-mkconfig -o /boot/grub/grub.cfg`

### UEFI
Use systemd-boot so we don't have to install any extra packages and verify EFI varibles are working:

`ls /sys/firmware/efi/efivars`

Set /boot partition so bootloader knows:

`bootctl --path=/boot install`

Find PARTUUID for `root`|`/` boot entry:

`blkid -s PARTUUID -o value /dev/sda2`

Make a template, add `intel-ucode` for microcode updates if you have a intel CPU and add root PARTUUID:

`nano /boot/loader/entries/arch.conf`

```
title          Arch Linux
linux          /vmlinuz-linux
initrd         /initramfs-linux.img /intel-ucode.img
options        root=PARTUUID=XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXX rw quiet
```

Paste or type above template

`bootctl update`

Edit boot loader:

`nano /boot/loader/loader.conf`

`Paste or Type below lines`

`default  arch`

`editor   0`

# Security
## Root
Give `root` user a password for security and accidents:

`passwd`

## User
Make a user for yourself:

`useradd -m -G wheel -s /bin/bash pheoxy`

Create a password for your user:

`passwd pheoxy`

Give user sudo permissions for updates and to install software:

`EDITOR=nano visudo`

uncomment `%wheel ALL=(ALL) ALL`

## Firewall
Needs finishing...

You can now reboot.

`exit`

`poweroff`

Remove USB Install Device and power back on.

# GUI
First we need `xorg` and our video drivers working properly so xorg will pick them up.

## Xorg Install
Install xorg:

`sudo pacman -Sy xorg xorg-xinit xorg-xrandr`

## Video Drivers
### ATI Driver Config
This for ATI GPU;s.

`sudo pacman -Sy xf86-video-ati mesa mesa-vdpau libva-mesa-driver libva-vdpau-driver`

`sudo nano /etc/mkinitcpio.conf`

`MODULES="radeon"`

`sudo mkinitcpio -p linux`

`sudo nano /etc/X11/xorg.conf.d/20-radeon.conf`

```
Section "Device"
	Identifier  "Radeon"
	Driver "radeon"
	Option "AccelMethod" "glamor"
        Option "DRI" "3"
        Option "TearFree" "on"
        Option "ColorTiling" "on"
        Option "ColorTiling2D" "on"
EndSection
```

Now we need to find Monitor name and availble resolutions:

`xrandr`

`sudo nano /etc/X11/xorg.conf.d/10-monitor.conf`

```
Section "Monitor"
    Identifier             "Monitor0"
EndSection

Section "Device"
    Identifier             "Device0"
    Driver                 "radeon"
EndSection

Section "Screen"
    Identifier             "Screen0"
    Device                 "Device0"
    Monitor                "Monitor0"
    DefaultDepth           24
    SubSection             "Display"
        Depth              16
        Modes              "1366x768_60.00"
    EndSubSection
EndSection
```

Reboot again to check it works.

`sudo reboot`

## Display Manager
You do not need a Display Manager, but it looks nice if your using KDE, XFCE, GNOME etc.

If not make sure to install your desktop enviroment first and then do this:

`sudo nano ~/.xserverrc`

```
#!/bin/sh

exec /usr/bin/Xorg -nolisten tcp "$@" vt$XDG_VTNR
```

`sudo chown pheoxy:pheoxy ~/.xserverrc`

`sudo nano ~/.bash_profile`

```
if [ -z "$DISPLAY" ] && [ -n "$XDG_VTNR" ] && [ "$XDG_VTNR" -eq 1 ]; then
  exec startx
fi
```

`sudo cp /etc/X11/xinit/xinitrc ~/.xinitrc`

`sudo chown pheoxy:pheoxy ~/.xinitrc`

`sudo nano ~/.xinitrc`

Comment out:

```
#twm &
#xclock -geometry 50x50-1+1 &
#xterm -geometry 80x50+494+51 &
#xterm -geometry 80x20+494-0 &
#exec xterm -geometry 80x66+0+0 -name login
```

And add your Desktop Enviroment to the bottom (i3 example):

```
exec i3
```

### LightDM
### SDDM
## Desktop Enviroment
### i3
It's also recommended to install a terminal manager otherwise you will have to use "CTRL+ALT+2" to install one later:

`sudo pacman -Sy i3 d-menu`

Reboot, select i3 and login to check if it started i3 Desktop Enviroment.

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

### Yaourt

`sudo pacman -Sy git`

```
git clone https://aur.archlinux.org/package-query.git
cd package-query
makepkg -si
cd ..
git clone https://aur.archlinux.org/yaourt.git
cd yaourt
makepkg -si
cd
```

### Fonts

`sudo pacman -Sy noto-fonts`

`sudo pacman -Sy ttf-dejavu`

`sudo pacman -Sy ttf-hack`

### Terminal:
urxvt terminal:

`sudo pacman -Sy rxvt`

### Startmenu:

`sudo pacman -Sy d-menu`

Monitor Configuration:

`sudo pacman -Sy arandr`

### Appearance
#### i3 Appearance
First we want to install the config software

`sudo pacman -Sy lxappearance qt4`

Icons:

`sudo pacman -Sy arc-icon-theme`

`sudo pacman -Sy elementary-icon-theme`