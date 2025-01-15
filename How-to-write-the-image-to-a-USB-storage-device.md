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
