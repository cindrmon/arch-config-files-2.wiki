# Arch Install (Simplified, ig)
## instructions by: Andy3153, DarkNemesis200 (Kuroshiro), and ArchWiki (https://wiki.archlinux.org/index.php/Installation_guide)

## LEGEND:
(#) --> Commands start with the hash symbol, which corresponds to root@archiso

(%) --> Comments (non-commands) start with the percent symbol

## LET'S BEGIN!
### Phase 0: Pre-Installation

Not much to do the commands, but just download the archlinux iso from their website

https://www.archlinux.org/download/

use rufus (https://rufus.ie/) to burn iso into flash drive.

*Note: if you want to easily make partitions as a beginner with a GUI interface, download gparted (https://downloads.sourceforge.net/gparted/gparted-live-1.1.0-5-amd64.iso) and YUMI UEFI (https://www.pendrivelinux.com/downloads/YUMI/YUMI-UEFI-0.0.2.4.exe) so you can multiboot archlinux and gparted. Remember to boot first to Gparted so that you can prepare the partitions beforehand. Disregard this step if you will not use Gparted.*

### Phase 1: Installation

boot into archlinux live from the flash drive. this is where the first commands begin

#### Step 0. Check for wifi connection/wired connection

**For Wifi connection:**
```
# wifi-menu
```
pops up a gui to seek your wifi connection and lets you connect it for the rest of the install
```
# netctl enable
```
then press TAB.

**For Wired Connection:**
```
# dhcpcd
```

Then, check your internet connection by running this command:
```
# ping www.google.com -c 4
```
If there is ping, or the output is similar to this, then you have working internet:
```
PING www.google.com (172.217.26.132) 56(84) bytes of data.
64 bytes from hkg12s21-in-f4.1e100.net (172.217.26.132): icmp_seq=1 ttl=116 time=67.9 ms
64 bytes from hkg12s21-in-f4.1e100.net (172.217.26.132): icmp_seq=2 ttl=116 time=67.6 ms
64 bytes from hkg12s21-in-f4.1e100.net (172.217.26.132): icmp_seq=3 ttl=116 time=68.0 ms
64 bytes from hkg12s21-in-f4.1e100.net (172.217.26.132): icmp_seq=4 ttl=116 time=67.7 ms
^C
--- www.google.com ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3003ms
rtt min/avg/max/mdev = 67.574/67.797/67.957/0.154 ms
```


#### Step 1. Formatting Drives
This could be done using gparted (booting into gparted iso first) or fdisk, in which idk how to format using fdisk

for gparted formatting, use YUMI UEFI instead of rufus to have archlinux and gparted livebooted into your flash drive

**Formatting for UEFI:**

*fat32 partition* (For /boot/efi) -> 100MiB
*swap partition* (for swap) -> Depending on your RAM

> if RAM is 4GiB or less, swap must be twice the size of RAM

> if RAM is more than 4GiB, swap must be half the size of RAM, or at least 4GiB of swap

*ext4 partition* (For Main Arch Boot) -> Entire Remaining Disk Space

#### Step 2. Mounting Drives
**For UEFI**
```
# mkdir /mnt/boot /mnt/boot/efi
```
makes a directory "/boot/efi" into the hard drive you're installing to

**For EFI/Legacy**

no idea.. sorry

After that, check your partitions using this command:
```
# lsblk
```
typically, you look for the size of your hard drive and its subsidiaries to know which hard drive to mount into, its the one you just recently formatted.

*example output of $ lsblk*
```
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
sda      8:0    0 465.8G  0 disk
└─sda1   8:1    0 465.8G  0 part
sdb      8:16   0 931.5G  0 disk
├─sdb1   8:17   0   450M  0 part
├─sdb2   8:18   0   100M  0 part
├─sdb3   8:19   0    16M  0 part
├─sdb4   8:20   0 464.8G  0 part
├─sdb5   8:21   0   471M  0 part
└─sdb6   8:22   0 465.8G  0 part
sdc      8:32   0 465.8G  0 disk
├─sdc1   8:33   0   128M  0 part
└─sdc2   8:34   0 465.7G  0 part
sdd      8:48   0  74.5G  0 disk
├─sdd1   8:49   0   100M  0 part
└─sdd2   8:50   0  74.4G  0 part
```

for example, the hard drive I want to install is in sdd,
use those partitions.

```
# mount /dev/sdxx /mnt   
# mount /dev/sdxy /mnt/boot/efi
```
NOTE: sdxx must be the ext4 formatted partition, and sdxy must be the fat32 formatted partition. In my case it will become:
```
# mount /dev/sdd2 /mnt
# mount /dev/sdd1 /mnt/boot/efi
```

and your output should look something like this:
```
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
sda      8:0    0 465.8G  0 disk
└─sda1   8:1    0 465.8G  0 part
sdb      8:16   0 931.5G  0 disk
├─sdb1   8:17   0   450M  0 part
├─sdb2   8:18   0   100M  0 part
├─sdb3   8:19   0    16M  0 part
├─sdb4   8:20   0 464.8G  0 part
├─sdb5   8:21   0   471M  0 part
└─sdb6   8:22   0 465.8G  0 part
sdc      8:32   0 465.8G  0 disk
├─sdc1   8:33   0   128M  0 part
└─sdc2   8:34   0 465.7G  0 part
sdd      8:48   0  74.5G  0 disk
├─sdd1   8:49   0   100M  0 part /mnt/boot/efi
└─sdd2   8:50   0  74.4G  0 part /mnt
```
where they are mounted respectively.

#### Step 3. Installing Required Stuff
```
# pacstrap /mnt base base-devel linux linux-firmware
```
pacstrap is the arch installer
it will install it in the /mnt directory, which is in sdd2
the packages it will install are:
*base, base-devel, linux, and linux-firmware*
*base* and *base-devel* are arch stuff
*linux* and *linux-firmware* are kernel stuff
you can probably change that somehow

wait for it to download and install in your hard drive
please, oh please, use proper internet
bad internet connection will ruin your installation ;-;

#### Step 4. Configuring Required Stuff
**4.1: fstab**
Fstab is how all your partitions are mounted, a very important step

run this command to generate an fstab file:
```
# genfstab -U /mnt >> /mnt/etc/fstab
```
generates an fstab file and puts it into /etc/fstab in your installed hard drive

**4.2: arch-chroot to your newly installed Arch Boot**
```
# arch-chroot /mnt
```
you can finally access your arch install through that
from arch live

**4.3: Set Timezone**
```
# ln -sf /usr/share/zoneinfo/Region/City /etc/localtime
```
*note: type /user/share/zoneinfo first, then press tab to select your region and city individually, then press enter*
after doing that command, run the follow up command:
```
# hwclock --systohc
```
**4.4: Localization**
set your locale by running this command first:
```
# nano /etc/locale.gen
```
*(note: if you don't have nano installed, run this command first:*
```
# pacman -S nano
```
*)*

then, while you are editing the locale.gen file, uncomment (remove the # sign) `en_US.UTF-8 UTF-8`.
To help you out with the process, press `Ctrl+W` then paste `en_US.UTF-8 UTF-8` without the quotes then press
`Enter`, then uncomment the line.

To save the file, press `Ctrl+O` and press `Enter`. To exit, press `Ctrl+X`.

After that, run this command:
```
# locale-gen
```
this will update and generate your selected locale to the system

**4.5: Set your PC Hostname**
Firstly, you set your hostname, or your PC name using this command:
```
# echo <PC_name_here> > /etc/hostname
```
where `/etc/hostname` is where your PC name or hostname can be accessed and recognized throughout your system.

Also, you might have to edit your `/etc/hosts` file as well, since this is if in case, you are doing some server stuff.

To do this, open the `/etc/hosts` file using your editor of choice, but as of now, we use nano:
```
# nano /etc/hosts
```

To which you'll see something like this:
```
# Static table lookup for hostnames.
# See hosts(5) for details.
```

You must edit your `/etc/hosts` file to look something like this instead:
```
# Static table lookup for hostnames.
# See hosts(5) for details.

127.0.0.1	localhost
::1		localhost
127.0.1.1	<PC_name_here>.localdomain	<PC_name_here>
```

You also have to take note that for `127.0.1.1`, you have to put your **exact** PC name that you made a couple minutes earlier as you were writing it on `/etc/hostname`.

Don't forget to save. If in case you don't know how to save, if you're using nano, press `Ctrl+O`, then `Enter`, then `Ctrl+X` to exit. In vim, type `:wq` to save end exit.

**4.6: Adding a user**
Add a user by running this command:
```
# useradd -m -g wheel -G audio,video,uucp,users <username_here>
```

Add a password for that user by running this command:
```
# passwd <username_here>
```

**4.7 Setting up visudo**

*Note: if you cannot access visudo, chances are `sudo` is not installed. So type `pacman -S sudo` to install `sudo` just in case.*

visudo is an alias that accesses the sudoers file, and it holds one of the most important parts of the arch linux installation, since it holds those who have persmissions to use the sudo command. The only way to access the sudoers file is through visudo, and it would highly rely on your default editor in accessing it. Since I assume you installed nano and nothing else, you may end up using nano as the default editor for visudo. But if you want to change that, all you have to do is to do this command instead of just plain `visudo`:
```
# EDITOR=<editor_of_choice> visudo
```

Now you have access to the sudoers file. The sudoers file is very long, but the only important lines to edit out are these:
```
...
## Uncomment to allow members of group wheel to execute any command
# %wheel ALL=(ALL) ALL

## Same thing without a password
# %wheel ALL=(ALL) NOPASSWD: ALL

## Uncomment to allow members of group sudo to execute any command
# %sudo ALL=(ALL) ALL
...
```

You can search for these lines of code by doing `Ctrl+W` and look up for either of those strings (if you're using nano).

What you're supposed to do is to uncomment either the wheel or the sudo line. An example is that I want to only have the group `sudo` have sudo access. So your example output should be this:

```
...
## Uncomment to allow members of group wheel to execute any command
# %wheel ALL=(ALL) ALL

## Same thing without a password
# %wheel ALL=(ALL) NOPASSWD: ALL

## Uncomment to allow members of group sudo to execute any command
%sudo ALL=(ALL) ALL
...
```

Then, save and quit out of the editor, and the permissions to use sudo are saved.


#### Step 5. Configuring GRUB

**5.0: make sure you're into the root of your system.**
if you still haven't rerun this command:
```
# arch-chroot /mnt
```

**5.1: Install GRUB**
```
# pacman -S grub
```

**5.2: Remount /boot/efi by running this command:**
```
# mount /dev/sdxy
```
*Note: The sdxy is the same as the one from when you are mounting it from a few steps ago*

**5.3: grub-install to your Arch Boot**
```
# grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB /dev/sdxy
```
**5.4: grub-mkconfig**
```
# grub-mkconfig -o /boot/grub/grub.cfg
```

#### Step 6: For Network Drivers
since your arch install is now a working installation of arch, it still doesn't have Network drivers (regardless if you're using wired or wireless. **forgetting this step will lead you into having no network drivers installed, and you cannot access the internet, so beware!**) in that case, do the following commands first before rebooting if you want working internet installed in your Arch Boot

**6.0: Make sure you are still in your arch-chroot, and not in arch live root. refer to step 5.0**

**6.1: Download and install networkmanager**
```
# pacman -S networkmanager
```

**6.2: run this command to enable Networkmanager and start NetworkManager in your Arch Boot.**
```
# sudo systemctl enable network-manager && sudo systemctl start network-manager
```
**6.3: Reboot your pc and remove your flash drive**
```
# reboot
```

### Phase 2: Post-Installation
now that you got your base install, login to your newly installed Arch Linux machine and do the next following steps if you want a DE/DM.

#### Step 0. Check for wifi/internet via ethernet by running these commands:
```
# systemctl enable NetworkManager
# systemctl start NetworkManager

% starts NetworkManager again, if you haven't done it yet

# nmcli device wifi list
% scans for wifi networks

# nmcli device wifi connect <SSID_here> password <SSID_passwd_here>
% connects to your internet router through SSID and Password

```

Double check your internet by running this command:
```
# ping www.google.com -c 4
```
If there is ping, or the output is similar to this, then you have working internet:
```
PING www.google.com (172.217.26.132) 56(84) bytes of data.
64 bytes from hkg12s21-in-f4.1e100.net (172.217.26.132): icmp_seq=1 ttl=116 time=67.9 ms
64 bytes from hkg12s21-in-f4.1e100.net (172.217.26.132): icmp_seq=2 ttl=116 time=67.6 ms
64 bytes from hkg12s21-in-f4.1e100.net (172.217.26.132): icmp_seq=3 ttl=116 time=68.0 ms
64 bytes from hkg12s21-in-f4.1e100.net (172.217.26.132): icmp_seq=4 ttl=116 time=67.7 ms
^C
--- www.google.com ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3003ms
rtt min/avg/max/mdev = 67.574/67.797/67.957/0.154 ms
```
#### Step 1. Install lightdm (or any preferrable dm).
```
# sudo pacman -Syyu && sudo pacman -S xorg lightdm lightdm-gtk-greeter lightdm-gtk-greeter-settings rxvt-unicode
```
*Note: 'sudo pacman -Syyu' updates repositories and installs updates, 'sudo pacman -S 'xorg lightdm lightdm-gtk-greeter lightdm-gtk-greeter-settings rxvt-unicode' installs necessary things for lightdm. You can prefer to install a different dm by looking up for other choices. This may either be sddm, gdm, etc. Refer to the ArchWiki for more details.*

#### Step 2. install whatever desktop environment you choose. just look up whatever DE you prefer and how to install it in arch, and you're good to go

*Note: installing 'xorg' and 'xserver' are really important when installing dms, des and wms. Without those two, none of them would work, and you'd probably remain in the DOS-like interface forever. But if you do prefer to use it that way, opening other instances of Arch linux can be done by holding 'Ctrl+Alt+<any_number>
'.*

#### Step 3. ???

#### Step 4. Profit

##--NOTHING-FOLLOWS-##

thank you for reading this startup tutorial, is how my friends made me install arch, and im really thankful for them for helping me out in this tutorial!
