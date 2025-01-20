# What medium to use

My intention is a USB flash drive, also called a USB key or thumbdrive.

You can also use a USB hard disk or a USB SSD. It's a bit of a waste of space but you can use the drive for other storage as well.

If you have a computer with USB but it can't boot from it, there are ways around it; see the page titled [[How to boot from your new DOS USB key]]. 

If you have a pre-USB machine, you could fit a CD card and use that. See at the bottom of the page.

# Decompress the image

The disk image is Zip-compressed. Unzip it. You should end up with a file called _something.zip_ such as `svardos-fat16.img`.

No Zip program? Try [7Zip](https://7-zip.org/). It's free, fast, and works on Windows and Linux.

If for some strange reason any Mac with an Intel chip can't just do it unaided, try [The Unarchiver](https://theunarchiver.com/) or [Stuffit Expander](https://stuffit.com/#downloads).

# Linux or other Unix-like

If you are using Linux or a Unix-like OS such as a BSD, you can simply use the `dd` command.

Insert your USB key. Find what device your USB key is.

Then, write to USB with the `dd` command: 

````
dd if=svardos-fat16.img of=/dev/$YOUR_USB_DEVICE status=progress  
````

# Windows

[Rufus](https://rufus.ie/en/) is pretty good, although it can be slow.

Download and run. You do not even need to install it before use.

# Any GUI OS

[Balena Etcher](https://etcher.balena.io/) is very big for this simple task, but it's pretty, easy, free, and it does the job. Versions are available for Windows, Linux, and macOS.


# Other media

A [CF Card](https://en.wikipedia.org/wiki/CompactFlash) is basically an EIDE/PATA solid-state disk. A cheap adaptor - [this is an example](https://www.ebay.co.uk/itm/255164519760) -- costs under £5 and will let you put a small CF card in an old PC as its hard disk.

Write my image to a CF card, put the card in something like that, and you can use this on a pre-USB computer. This will take you back to early 1990s hardware.

**Hint:** It is important to choose a _small_ CF card. If the PC is over 30 years old, keep to less than 512MB. If it is 25-30 years old, keep to under 8GB.

I could have made this an ISO file that you can boot in an optical drive such as a CD-ROM or DVD drive. I didn't for a simple and obvious reason: it should work, but you will have no way to save your work!
 
