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
## Boot

# Security
## Root
## User
## Firewall

# GUI
## Display Manager
### LightDM
### SDDM
## Desktop Enviroment
### i3

# Additonal Software