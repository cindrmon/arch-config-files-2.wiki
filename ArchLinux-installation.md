# Arch Install EFI/UEFI (Simplified, ig)
*updated May 2021*

### instructions by: Andy3153, DarkNemesis200 (Kuroshiro), and ArchWiki (https://wiki.archlinux.org/index.php/Installation_guide)

---
---

## LEGEND:
```
($) --> Commands start with the dollar-sign symbol, which corresponds to root@archiso. 

(%) --> Comments (non-commands) start with the percent symbol.

(#) --> Comments (non-commands) inside system files contain the hash symbol.
```
---
---

## LET'S BEGIN!

### Phase 0: Pre-Installation
#### Not much to do the commands, but just download the archlinux iso from their website. [(Click Here for the website)]( https://www.archlinux.org/download/)
use rufus [(Click Here)](https://rufus.ie/) to burn iso into flash drive.

> *NOTE: if you want to easily make partitions as a beginner with a GUI interface, download gparted (https://downloads.sourceforge.net/gparted/gparted-live-1.1.0-5-amd64.iso) and YUMI UEFI (https://www.pendrivelinux.com/downloads/YUMI/YUMI-UEFI-0.0.2.4.exe) so you can multiboot archlinux and gparted. Remember to boot first to Gparted so that you can prepare the partitions beforehand. Disregard this step if you will not use Gparted.*

> *UPDATE (2020-09-12)*: *A Friend of mine experienced a bug on later versions of Arch Linux, notably ones after the 2020.07.01 iso, where wifi-menu doesn't work at all. If you want to use the wifi-menu, it is recommended to use an older installer, which is still available by [clicking this button.](https://www.archlinux.org/releng/releases/) This is just a heads up while you're installing Arch Linux, especially if you don't have ethernet connection on your target device.* 

> *UPDATE (2021-05-31)*: *PLEASE DISREGARD THE PREVIOUS UPDATE! wifi-menu has actually been deprecated and replaced with iwctl. The steps to connect via wifi have now been updated to compensate for iwctl.*

### Phase 1: Installation

boot into archlinux live from the flash drive. this is where the first commands begin

#### Step 0. Check for wifi connection/wired connection

**For Wifi connection using iwctl:** (For Archlinux 2020-07-xx and higher)

> Reference: [iwd](https://wiki.archlinux.org/title/Iwd#iwctl)

1. Enter into iwctl using this command:
```
$ iwctl
```

2. Check for the appropriate wireless network drivers using this command. You will need this all throughout iwctl.
```
[iwd]$ device list
```
> Typically for the devices, it would either be `wlan0`, or `wlpxs0`, or something similar. You will need it for the rest of the commands from this point.

3. Scan for wifi networks using this command.
```
[iwd]$ station <device_name> get-networks
```

4. Connect to wifi network using this command.
```
[iwd]$ station <device_name> connect <network_name>
```

5. Exit `iwd` by pressing `Ctrl+C`, and test for ping.

**For Wifi connection using wifi-menu:** (For Archlinux 2020-06-xx and lower)

Do these commands if you are planning to use your wifi connectivity on your preferred device. Also take note of the stuff about using an older iso of archlinux if you want to utilize the wifi capabilities.

```
$ wifi-menu         % starts up wifi menu 
$ netctl enable     % enables wifi-menu interface
```
then press TAB.

**For Wired Connection:**
It might come in automatically if you have it wired, you can skip to checking your ping if you have internet connection.

**Then, check your internet connection by running this command:**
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

**There are two ways of formatting drives, the graphical way, which uses Gparted (which uses multiboot setup live flash drive, so you must refer back to the top note), or through fdisk, which is an archlinux built-in way of partitioning your hard drive**

**Either way, you must end up having 3 partitions when you type out the command `fdisk -l`, like this example table:**
```
Disk /dev/sda: 16 GiB, 17179869184 bytes, 33554432 sectors
Disk model: VBOX HARDDISK 
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 033918DA-3CFE-4A8F-A030-2712D173606B

Device         Start       End   Sectors   Size Type
/dev/sda1       2048    206847    204800   100M EFI System
/dev/sda2     206848   8595455   8388608     4G Linux swap
/dev/sda3    8595456  33554398  24958943  11.9G Linux filesystem
```
>> *This example fdisk is from a virtual machine, results may vary. The important thing is that you must at least have 3 artitions*
>> *Another thing to take note is that the first two partitions have a constant size, except for swap (see details below), especially for the EFI partition*


> *Note: Linux Swap is optional if you have enough memory. Either way, refer to these notes:*
> *if RAM is 4GiB or less, swap must be twice the size of RAM*
>
> *if RAM is more than 4GiB, swap must be half the size of RAM, or at least 4GiB of swap, or none at all, depends on your needs* 

**1a. Using Gparted**
In using Gparted for your creating your partition table, it seems intuitive enough for you to edit out your partition table. As long as you get to make 3 partitions as found above, and you partition the right hard drive for your arch install, it will be enough.

**1b. Using Fdisk**
In using Fdisk, follow along these commands.

***1b-Step 0. type this command to know which hard drive you want to partition.***
```
lsblk
```

The output should be like this:
```
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
loop0    7:0    0 534.8M  1 loop /run/archiso/sfs/airootfs
sda      8:0    0    16G  0 disk 
sr0     11:0    1   651M  0 rom  /run/archiso/bootmnt
```

In my case,I will partition the sda drive, since that is where I will install my Archlinux. Again, results may vary. You must have to take note of other partitions installed as well, if you're dealing with dual-boot. An examle `lsblk` output would be like this:
```
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
loop0    7:0    0 534.8M  1 loop /run/archiso/sfs/airootfs
sda      8:0    0 232.9G  0 disk 
├─sda1   8:1    0   529M  0 part 
├─sda2   8:2    0   100M  0 part 
├─sda3   8:3    0    16M  0 part 
├─sda4   8:4    0  93.3G  0 part 
├─sda5   8:5    0   100M  0 part 
└─sda6   8:6    0 115.6G  0 part
sr0     11:0    1   651M  0 rom  /run/archiso/bootmnt
```

So, it is best to plan ahead when installing archlinux with dual boot.

***1b-Step 1. run fdisk on your preferred disk using this command:***
```
$ fdisk /dev/sd_
```

where sd_ would be your preferred disk from the `lsblk` command. In my case, that would be `/dev/sda`, but in your case, it might vary for you.

Your output would look something like this:
```
Welcome to fdisk (util-linux 2.36).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

Device does not contain a recognized partition table.
Created a new DOS disklabel with disk identifier 0x8ba9ae70.

Command (m for help):
```

***1b-Step 2. Create your GPT Partition table by pressing `g` on your keyboard:***
```
Welcome to fdisk (util-linux 2.36).
...
Command (m for help): g
```

Then Press `Enter`. You should have this output:
```
Created a new GPT disklabel (GUID: 00B0F3B8-A094-8649-8685-8CC9F68C6B71).

Command (m for help): 
```
This should give you a GPT Partition table, which should let you have 128 partitions in your hard drive. (But I doubt anyone would reach 128 partitions, which is more than enough for you).

***1b-Step 3. Start making your partitions by typing `n` on your keyboard. It should look something like this when your press enter:***
```
...
Command (m for help): n
Partition number(1-128, default 1): 
```

Follow along with this final output to make the EFI partition after you start making your partitions with `n`.

```
...
Command (m for help): n
Partition number(1-128, default 1): 
First sector(2048-33554398, default 2048): 
Last sector, +/-sectors or +/-size{K,M,G,T,P} (2048-33554398, default 33554398): +100M

Created a new partition 1 of type 'Linux Filesystem' and of size 100MiB.

Command (m for help): 
```
Empty areas mean that you just need to press enter to set the default value.

Do the same thing for the swap and your root directory. The only thing you would be editing is the last sector, which will set the size of that partition. 

After you're done with that procedure, you must end up with this when you type the `p` commmand:
```
...
Command (m for help): p
Disk /dev/sda: 16 GiB, 17179869184 bytes, 33554432 sectors
Disk model: VBOX HARDDISK 
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 2047D9D2-6CDC-6744-8EFD-6D7CDCE77440

Device         Start       End   Sectors   Size Type
/dev/sda1       2048    206847    204800   100M Linux Filesystem
/dev/sda2     206848   8595455   8388608     4G Linux Filesystem
/dev/sda3    8595456  33554398  24958943  11.9G Linux Filesystem

Command (m for help):
```
***1b-Step 4. Change the type of partition:***
To change the type of partition, press `t` on the commandline and press enter. You will be greeted with this command:
```
...
Command (m for help): t
Partition number (1-3, default 3):
```

Since we only made 3 partitions, we know which partition number is which (1 -> EFI, 2 -> swap, 3 -> root).

Let's start with modifying the first partition. Follow along these commands to set it up as EFI System.

```
...
Command (m for help): t
Partition number (1-3, default 3): 1
Partition type (type L to list all types): 1

Changed type of partition 'Linux filesystem to 'EFI System'.

Command (m to help):
```

As you can see, there is an option for you to see other types of partition by typing `L`. The most important ones to take note are `1 (EFI System)` and `19 (Linux swap)`.

Do the same procedure for partition type 2. We can leave partition type 3 alone, since it is already default to `Linux filesystem` and that's what we want.

The final output should be like this:
```
...
Command (m for help): p

Disk /dev/sda: 16 GiB, 17179869184 bytes, 33554432 sectors
Disk model: VBOX HARDDISK 
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 2047D9D2-6CDC-6744-8EFD-6D7CDCE77440

Device         Start       End   Sectors   Size Type
/dev/sda1       2048    206847    204800   100M EFI System
/dev/sda2     206848   8595455   8388608     4G Linux swap
/dev/sda3    8595456  33554398  24958943  11.9G Linux Filesystem

Command (m for help):
```

This is exactly what we wanted from the expected output shown on the top of this step.

To write/save this onto your hard drive, press `w` on the commandline, and it would automatically exit the program as it saves. This should be the corresponding output for that:
```
...
Command (m for help): w
The partition table has been altered.
Calling ioctl() to re-read partition table.
Syncinc disks.

root@archiso ~ #
```

***1b-Step 5. Format the partitions:***

The final step is to format it to the right filesystem. This is different from making the partition table since making the partition table means that we're allocating space for each partition, but it is not formatted on the right filesystem for each. This is the step to do so.

To start formatting a partition, we must list all the partitions either through using `fdisk -l` or `lsblk`. Either way, it must output the partition table we just made a while ago.

`lsblk` output:
```
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
loop0    7:0    0 534.8M  1 loop /run/archiso/sfs/airootfs
sda      8:0    0    16G  0 disk
├─sda1   8:1    0   100M  0 part 
├─sda2   8:2    0     4G  0 part  
└─sda3   8:3    0  11.9G  0 part 
sr0     11:0    1   651M  0 rom  /run/archiso/bootmnt
```

`fdisk -l` output:
```
Disk /dev/sda: 16 GiB, 17179869184 bytes, 33554432 sectors
Disk model: VBOX HARDDISK 
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 033918DA-3CFE-4A8F-A030-2712D173606B

Device         Start       End   Sectors   Size Type
/dev/sda1       2048    206847    204800   100M EFI System
/dev/sda2     206848   8595455   8388608     4G Linux swap
/dev/sda3    8595456  33554398  24958943  11.9G Linux filesystem

Disk /dev/loop0: 734.78MiB, 560738304 bytes, 1095192 sectors 
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
```

To do the actual partitioning, your command would be `mkfs.<filesystem_type> [flags] /dev/sdxx`, where `/dev/sdxx` would be your target drive.

Which means, for the EFI partition, your command would be like this:
```
$ mkfs.fat -F32 /dev/sda1
```
*It is only `mkfs.fat` because there are multiple types of `FAT` filesystems, like fat32, fat16, exfat, etc. But what we want is fat32, so we must add the `-F32` flag to format it to fat32.*

Do the same thing for the Linux Filesystem partition:
```
$ mkfs.ext4 /dev/sda3
```

Linux filesystems can either be ext4 or btrfs depending on your preference of filesystem. But for beginners, it is recommended to just use ext4 instead, but the process is the same.

Finally, for swap partition, the commands would be different.
```
$ mkswap /dev/sda2
$ swapon /dev/sda2
```
`mkswap` is the command for making a swap partition/swapfile. And to utilize it, we use the `swapon` command.

And now you're all set to go to the next step.

#### Step 2. Mounting Drives
**For EFI/UEFI**
```
$ mkdir /mnt/boot /mnt/boot/efi
```
makes a directory "/boot/efi" into the hard drive you're installing to

After that, check your partitions using this command:
```
$ lsblk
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
$ mount /dev/sdxx /mnt   
$ mount /dev/sdxy /mnt/boot/efi
```
NOTE: sdxx must be the ext4 formatted partition, and sdxy must be the fat32 formatted partition. In my case it will become:
```
$ mount /dev/sdd2 /mnt
$ mount /dev/sdd1 /mnt/boot/efi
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
$ pacstrap /mnt base base-devel linux linux-firmware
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
$ genfstab -U /mnt >> /mnt/etc/fstab
```
generates an fstab file and puts it into /etc/fstab in your installed hard drive

**4.2: arch-chroot to your newly installed Arch Boot**
```
$ arch-chroot /mnt
```
you can finally access your arch install through that
from arch live

**4.3: Set Timezone**
```
$ ln -sf /usr/share/zoneinfo/Region/City /etc/localtime
```
*note: type /user/share/zoneinfo first, then press tab to select your region and city individually, then press enter*
after doing that command, run the follow up command:
```
$ hwclock --systohc
```
**4.4: Localization**
set your locale by running this command first:
```
$ nano /etc/locale.gen
```
*(note: if you don't have nano installed, run this command first:*
```
$ pacman -S nano
```
*)*

then, while you are editing the locale.gen file, uncomment (remove the # sign) `en_US.UTF-8 UTF-8`.
To help you out with the process, press `Ctrl+W` then paste `en_US.UTF-8 UTF-8` without the quotes then press
`Enter`, then uncomment the line.

To save the file, press `Ctrl+O` and press `Enter`. To exit, press `Ctrl+X`.

After that, run this command:
```
$ locale-gen
```
this will update and generate your selected locale to the system

**4.5: Set your PC Hostname**
Firstly, you set your hostname, or your PC name using this command:
```
$ echo <PC_name_here> > /etc/hostname
```
where `/etc/hostname` is where your PC name or hostname can be accessed and recognized throughout your system.

Also, you might have to edit your `/etc/hosts` file as well, since this is if in case, you are doing some server stuff.

To do this, open the `/etc/hosts` file using your editor of choice, but as of now, we use nano:
```
$ nano /etc/hosts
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
$ useradd -m -g wheel -G audio,video,uucp,users <username_here>
```

Add a password for that user by running this command:
```
$ passwd <username_here>
```

**4.7 Setting up visudo**

*Note: if you cannot access visudo, chances are `sudo` is not installed. So type `pacman -S sudo` to install `sudo` just in case.*

visudo is an alias that accesses the sudoers file, and it holds one of the most important parts of the arch linux installation, since it holds those who have persmissions to use the sudo command. The only way to access the sudoers file is through visudo, and it would highly rely on your default editor in accessing it. Since I assume you installed nano and nothing else, you may end up using nano as the default editor for visudo. But if you want to change that, all you have to do is to do this command instead of just plain `visudo`:
```
$ EDITOR=<editor_of_choice> visudo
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
$ arch-chroot /mnt
```

**5.1: Install GRUB**
```
$ pacman -S grub
```

**5.2: Remount /boot/efi by running this command:**
```
$ mount /dev/sdxy
```
*Note: The sdxy is the same as the one from when you are mounting it from a few steps ago*

**5.3: grub-install to your Arch Boot**
```
$ grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB /dev/sdxy
```
**5.4: grub-mkconfig**
```
$ grub-mkconfig -o /boot/grub/grub.cfg
```

#### Step 6: For Wifi Drivers
since your arch install is now a working installation of arch, it still doesn't have wifi drivers (unless you're using wired connection) in that case, do the following commands first before rebooting if you want working wifi installed in your Arch Boot

**6.0: Make sure you are still in your arch-chroot, and not in arch live root. refer to step 5.0**

**6.1: Download and install networkmanager**
```
$ pacman -S networkmanager
```

**6.2: run this command to enable Networkmanager upon reboot of your pc to Arch**
```
$ sudo systemctl enable NetworkManager
```
**6.3: Reboot your pc and remove your flash drive**
```
$ reboot
```

### Phase 2: Post-Installation
now that you got your base install, login to your newly installed Arch Linux machine and do the next following steps if you want a DE/DM.

#### Step 0. Check for wifi/internet via ethernet by running these commands:
```
$ systemctl enable NetworkManager
$ systemctl start NetworkManager

% starts NetworkManager again, if you haven't done it yet

$ nmcli device wifi list
% scans for wifi networks

$ nmcli device wifi connect <SSID_here> password <SSID_passwd_here>
% connects to your internet router through SSID and Password

```

Double check your internet by running this command:
```
$ ping www.google.com -c 4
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
*Note: 'sudo pacman -Syyu' updates repositories and installs updates, 'sudo pacman -S 'xorg lightdm lightdm-gtk-greeter lightdm-gtk-greeter-settings rxvt-unicode' installs necessary things for lightdm. You can prefer to install a different dm by looking up for other choices. This may either be sddm, gdm, etc. Refer to the [ArchWiki](https://wiki.archlinux.org/) for more details.*

#### Step 2. install whatever desktop environment you choose. just look up whatever DE you prefer and how to install it in arch, and you're good to go

*Note: installing 'xorg' and 'xserver' are really important when installing dms, des and wms. Without those two, none of them would work, and you'd probably remain in the DOS-like interface forever. But if you do prefer to use it that way, opening other instances of Arch linux can be done by holding 'Ctrl+Alt+<any_number>
'.*

#### Step 3. ???

#### Step 4. Profit

##--NOTHING-FOLLOWS-##

thank you for reading this startup tutorial, is how my friends made me install arch, and im really thankful for them for helping me out in this tutorial!
