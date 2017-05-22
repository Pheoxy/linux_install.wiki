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
## BIOS
### Partitioning
#### Encryption
## UEFI
### Partitioning
#### Encryption

# Base Install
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