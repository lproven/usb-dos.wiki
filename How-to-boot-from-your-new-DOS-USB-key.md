# BIOS support

This is non-negotiable. You **NEED** this.

DOS – any form of DOS – can only run on computers with either a legacy BIOS or UEFI firmware with a CSM module.

This includes MS-DOS, IBM PC DOS, DR-DOS, FreeDOS and SvarDOS. There is nothing I can do about it.

# Booting from the key

Insert the key, then turn the PC on. If it doesn't boot, on many machines, pressing `F12` when the machine is turned on will give a boot menu; choose the USB device, and try again.

If it's not available, you can try changing the defaults.

# Entering the setup program

You must work out how to get into your PC or laptop's firmware setup program. I can't give universal instructions because there is no universal way. How to get into the firmware settings is different for every different make and model of PC. It might be `F1`, `F2`, `F10`, `F11`, `Ctrl+Alt+S` or something else. 

Find your make and model. (Often this is as simple as looking for a label on the _bottom_ of a laptop, or on the back panel of a desktop PC where most of the cables plug in.) Once you know your make and model, try Googling for "dell latitude BIOS key" or "lenovo thinkpad BIOS key" or variations on that theme. 

Once you find how to get into your firmware settings, you need to check that you have **legacy boot** enabled in the boot settings. On many computers this is on a screen headed **BOOT**. 

You _might_ be able to set the DOS USB key as the primary device in here, but some vendors won't let you set a device that isn't always present.

Here is a handy list of keystrokes to get into BIOS setup:
 
![BIOS keystrokes](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgTrPCjCEocifiXL7ILIvB9HmVWb01pGrrB0uf6mfJ7t217QnwJmd8q-n9tP17ly8gCXaN3hX_5cEowDfbpLFOo-vS77odeHCteQiiKX9gwlgPLklymu7Z_fss7PfA2_XHXpId8HZN5nqiRJdBYJKZY2IoL5UClPUexTdGw5UHPCRHrMDdCLWB8xDSODgM/w835-h470/vazno-laptop-notebook-bios-uefi.jpg)

(Source: [Alpine Linux is the best for now](https://beogradsko.blogspot.com/2022/06/alpine-linux-is-best-for-now.html).)

# PCs that do not support booting from USB

Don't give up hope!

There is a program called the [PLOP boot manager](https://www.plop.at/en/bootmanagers.html).

It runs from a floppy disk or CD, and can boot an OS from USB even on PCs whose firmware does not support USB boot devices.

Read the [PLOP boot manager documentation](https://www.plop.at/en/bootmanagers.html) for more info.

I have used version 5 successfully. It is tiny and a very quick download. Follow the instructions to put it onto a floppy diskette or a CD-R disk, boot from that, and then pick the menu option to boot from USB.

# Other media

A [CF Card](https://en.wikipedia.org/wiki/CompactFlash) is basically an EIDE/PATA solid-state disk. A cheap adaptor - [this is an example](https://www.ebay.co.uk/itm/255164519760) -- costs under £5 and will let you put a small CF card in an old PC as its hard disk.

Write my image to a CF card, put the card in something like that, and you can use this on a pre-USB computer. This will take you back to early 1990s hardware.

**Hint:** choose a _small_ CD card. If the PC is over 30 years old, keep to less than 512MB. If it is 25-30 years old, keep to under 8GB.

I could have made this an ISO file that you can boot in an optical drive such as a CD-ROM or DVD drive. I didn't for a simple and obvious reason: it should work, but you will have no way to save your work.
 