# How to resize the image for differently-sized media

To write the the bootable DOS image onto a USB key, you need a key of that size or bigger. 

The first version is a 256 MB image, and it uses FAT16. It can be expanded to 512 MB and that should still be reasonably space-efficient. You could also expand it to 2 GB but it will waste a lot of space on such as volume, because the minimum allocation block becomes 16 kB. E.g. a file of 16.001 kB will take 32 kB of disk space.

I am working on a FAT32 image. 

The following applies to either FAT16 or FAT32.

Once you have written it onto a USB key, if the key is bigger, you might want to expand the partition to use all the key. 

DOS can't do this unaided. 

However, there is a very common free Linux tool which can do it, called [[GParted](https://gparted.org/)](https://gparted.org/). It is included in almost all Linux distributions' installation media, or you can install it.

There's also a standalone live image which is a much smaller download, if you don't have a Linux distro lying around: [[Gparted Live](https://gparted.org/livecd.php)](https://gparted.org/livecd.php). 

Download the Linux distribution of your choice; I like [[Ubuntu Unity](https://ubuntuunity.org/)](https://ubuntuunity.org/) and [[MX Linux](https://mxlinux.org/)](https://mxlinux.org/), for instance. 

If you don't want something so big, just get Gparted Live, or the only slightly bigger [[System Rescue](https://www.system-rescue.org/)](https://www.system-rescue.org/), which is under 1GB in size.

Here's the easy way to use it.

Get a _second_ USB key. 

Download a copy of [[Ventoy](https://www.ventoy.net/en/index.html)](https://www.ventoy.net/en/index.html) and unzip it. _You don't need to install it._ On Windows and Linux you can just run the program once it is decompressed.

Use Ventoy to format your second USB key.

Once it's done you can delete the download, if you want.

Then, simply _copy_ the ISO file you downloaded, a Linux distro or Gparted Live or System Rescue, or all of them, onto the new Ventoy key.

Once done, boot your computer from that key. _This does not have to be the computer you want to use the DOS key on._ You can do this stage on any x86 computer, including a UEFI-only machine if you want. 

_Then_ insert the DOS USB key _as well as_ the current Linux key. 

Now run Gparted. Select the DOS key from the list of drives at top left. Make sure you get the right device! You should see a drive with just one partition, of type FAT. Right-click it, and pick "Resize". Resize it to fill the USB key. (**Note** the maximum size for a FAT16 partition is just 2 GB.)

Click "Apply", and wait. It could take some tens of minutes, but should be just a minute or so.

Once done, quit Gparted, and shut down the computer.

Remove the DOS key and put it into the computer you want to use. Reboot and enjoy the extra space.

## A note to Windows users

There are several companies who will attempt to sell you tools to do this. I do not recommend any of them. Just follow the instructions above. It's safe, easy, it will cost you nothing, and it will not affect an installed Windows system in any way. You do not need to install any of these tools to use them: run them once, then erase them if you wish.