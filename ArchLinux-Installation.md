# Arch Install (Simplified, ig)
# instructions by: Andy3153, DarkNemesis200 (Kuroshiro), and ArchWiki
# https://wiki.archlinux.org/index.php/Installation_guide

# LEGEND:
	# # Comments (non-commands) start with the hash symbol
	# $ commands start with dollar sign symbol


# LET'S BEGIN!


# Phase 0: Pre-Installation
	
	# Not much to do the commands, but just download the archlinux iso
	# from their website
	# https://www.archlinux.org/download/

	# use rufus to burn iso into flash drive



# Phase 1: Installation

	# boot into archlinux live from the flash drive
	# this is where the first commands begin

	# STEP 0: Check for wifi connection/wired connection

	# For wifi connection:
		$ wifi-menu

		# pops up a gui to seek your wifi connection and lets you connect
		# it for the rest of the install

                $ netctl enable # press TAB

	# For wired connection:
                $ dhcpcd

	# STEP 1: Formatting drives
		# This could be done using gparted (booting into gparted iso first)
		# or fdisk, in which idk how to format using fdisk

		# for gparted formatting, use YUMI UEFI instead of rufus to have
		# archlinux and gparted livebooted into your flash drive

		# formatting for UEFI:

			# ext4 partition -> the entire disk space
			# swap partition -> for swap:
				# 4GiB or less == 2*swap GiB
				# more than 4GiB == swap/2 GiB
			# fat32 partition -> for /boot/efi
				# for next step

	# STEP 2: Mounting drives

		# for UEFI:
			$ mkdir /mnt/boot /mnt/boot/efi

			# makes a directory "/boot/efi" into the hard drive you're installing
			# to

		# for EFI (legacy):

			# no idea

		# thennnnnnn
		# check your partitions using the command:
			$ lsblk

			# typically, you look for the size of your hard drive and its 
			# subsidiaries to know which hard drive to mount into, its the
			# one you just recently formatted.

			# example output of $ lsblk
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

			# for example, the hard drive you want to install is sdd,
			# use those partitions.


		$ mount /dev/sdXX /mnt
			# -> sdXX must be the ext4 formatted partition
		$ mount /dev/sdXY /mnt/boot/efi 
			# -> sdXY must be the fat32 formatted partition
		$ mount ??? 	  ???
			# -> i dunno how to mount to swap tbh

		# in the example $ lsblk above, your target hard drive is sdd, 
		# and the fat32 partition is the 100MiB partition which is sdd1
		# and the ext4 partition is the 74.4GiB partition which is sdd2
		# soo, when you run $ lsblk again, it should look something like
		# this:

				# example output of $ lsblk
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

		# where they are mounted respectively

	# STEP 3: Installing required stuff

		# simply run this command:
			$ pacstrap /mnt base base-devel linux linux-firmware

			# pacstrap is the arch installer
			# it will install it in the /mnt directory, which is in sdd2
			# the packages it will install are:
			# base, base-devel, linux, and linux-firmware
			# base and base-devel are arch stuff
			# linux and linux-firmware are kernel stuff
			# you can probably change that somehow

			# wait for it to download and install in your hard drive
			# please, oh please, use proper internet
			# bad internet connection will ruin your installation ;-;


	# STEP 4: Configuring required stuff

			# STEP 4-1: Fstab
			# Fstab is how all your partitions are mounted, a very
			# important step

			# run this command to generate an fstab file:
				$ genfstab -U /mnt >> /mnt/etc/fstab

				# generates an fstab file and puts it into /etc/fstab
				# in your installed hard drive

			# STEP 4-2: go to the root of your installed HDD by running
			# this command:
				$ arch-chroot /mnt

				# you can finally access your arch install through that
				# from arch live

			# STEP 4-3: set the timezone by running this command:

				$ ln -sf /usr/share/zoneinfo/Region/City /etc/localtime


				# note: type /user/share/zoneinfo first, then press tab to
				# select your region and city individually, then press enter

				# after doing that command, run the follow up command:
					$ hwclock --systohc

			# STEP 4-4: Localization
				# set your locale by running this command first:
					$ nano /etc/locale.gen

					#(note: if you don't have nano installed, run this command first:
					#	$ pacman -S nano
					#	)

					# then, while you are editing the locale.gen file, uncomment
					# (remove the # sign) "en_US.UTF-8 UTF-8".
					# note: to help you out with the process, press Ctrl+W then 
					# paste "en_US.UTF-8 UTF-8" without the quotes then press
					# enter, then uncomment it

					# to save the file, press Ctrl+O and press enter
					# to exit, press Ctrl+X

				# after that, run this command:
					$ locale-gen

					# this will update and generate your selected locale to the
					# system

			# STEP 4-5: Adding a user
				# add a user by running this command:
					$ useradd -m -g wheel -G audio,video,uucp,users <username_here>

					# adds the user <username_here> 

				# add a password for your user by running this command:
					$ passwd <username_here>

	# STEP 5: Configuring GRUB

			# STEP 5-1: make sure you're into the root of your system.
			# if you still haven't rerun this command:
				$arch-chroot /mnt

			# STEP 5-2: install GRUB by running this command:
				$ pacman -S grub

				# uses pacman pkg manager to search and install grub
				# in your arch installed HDD

			# STEP 5-3: remount /boot/efi by running this command:
				$ mount /dev/sdXY /boot/efi

				# this mounting will be for your personal install, and not
				# anymore for the arch live mounting

			# STEP 5-4: do a grub-install by running this command:
				$ grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB /dev/sdXY

				# this will install GRUB in the /boot/efi folder, a
				# major requirement since that /dev/sdXY is for booting
				# into arch linux

			# STEP 5-5: do a grub-mkconfig by running this command:
				$ grub-mkconfig -o /boot/grub/grub.cfg

				# generates a grub.cfg file for you to boot into arch

		# STEP 6: (for wifi drivers)
		# since your arch install is now a working installation of arch, it
		# still doesn't have wifi drivers (unless you're using wired connection)
		# in that case, do the following commands first before rebooting if
		# you want working wifi installed in your archbox

			# STEP 6-0: Make sure you are in your arch machine, and not in the
			# arch live boot. 

			# STEP 6-1: download and install networkmanager by running this command:
				$ pacman -S networkmanager

			# STEP 6-2: run this command to enable networkmanager and start
			# networkmanager in your installed system:
				$ sudo systemctl enable network-manager && sudo systemctl start network-manager

	# STEP 7: Reboot by running this command:
		$ reboot

# Phase 2: POST-Installation

# now that you got your base install, login to your newly installed archlinux
# machine and do the next following steps if you want a DE

	# STEP 0: check for wifi by running these commands:
		$ systemctl enable NetworkManager
		$ systemctl start NetworkManager

		# starts network manager again, if you haven't done it yet

		$ nmcli device wifi list -> scans for wifi networks
		$ nmcli device wifi connect <SSID_here> password <SSID_passwd_here> -> connects to selected SSID through terminal

		# technically, nmcli is the network manager program running on cli

	# STEP 1: install lightdm for the login screen by running this command:
		$ sudo pacman -Syyu && sudo pacman -S xorg lightdm lightdm-gtk-greeter lightdm-gtk-greeter-settings rxvt-unicode

		# sudo pacman -Syyu  -> updates repositories and packages
		# sudo pacman -S xorg lightdm lightdm-gtk-greeter lightdm-gtk-greeter-settings rxvt-unicode
		#		-> installs lightdm and other necessary stuff

	# STEP 2: install whatever desktop environment you choose. just look up whatever DE you prefer and
	# how to install it in arch, and you're good to go

	# STEP 3: ???

	# STEP 4: profit


##--NOTHING-FOLLOWS-##

# thank you for reading this startup tutorial, is how my friends made me install arch, and im
# really thankful for them for helping me out in this tutorial!
