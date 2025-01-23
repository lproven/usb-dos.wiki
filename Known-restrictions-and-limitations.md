# Unintentional

The FAT32 images currently do not contain any tools to check or repair FAT32. The only FOSS tools I could find need advanced memory management which was too tricky to get working. I am open to suggestions.

Gparted (and related tools) cannot resize the 256 MB image. This is due to a limit in `parted`, not anything to do with the image itself. This means I can't fix it.

The mouse driver is the SvarDOS one. I have seen this misbehave. I could replace it if this proves to be a problem.

On some systems DOS can't read/write past the first 991MB of the drive. I am not yet sure why. I may partition around this issue. Suggestions welcome.

It is currently English language only. PRs for other languages welcome. I can assist in Français, Español, Deutsch, Čeština, Norsk, & Svenska -- but I do not personally work in any of them.

No programming languages are included. I meant this for writing prose (or verse), not writing code. I am open to persuasion, though. 

# Intentional

No antivirus.

No network stack.

No Internet tools.

No games. 

No disk cache. It would make it dangerous to turn the PC off, or to remove the key without rebooting. DOS from what is effectively an SSD is very fast anyway, so I left this turned off. 

No separate file manager; if you need that, DOSShell can do it. I could be persuaded though.
 
No USB drivers. The BIOS handles that. This means you can't use a USB keyboard or mouse. 

No filesystem drivers. It _is_ possible to access ext2, NTFS, HPFS and other filesystems from DOS, but with severe limitations and restrictions. Such tools increase risk and also use precious memory. I decided not to try and instead make it standalone.

No defragmenter. This is unnecessary on USB media and could damage the contents. *Do not try to defragment it!* It will not make any improvement but it will wear out the key faster.  

## Graphical desktops and multitaskers

DOSShell can do task switching. You can interrupt a program, leaving it loaded in RAM, switch to DOSShell, and launch another. Currently this is disabled because it stops Acrobat Reader working.

No Microsoft Windows and no Windows apps. Windows is not "abandonware." 

I have tried ViewMax, GEM, and GEOS. If there is a call for this, it's possible.

In theory, DESQview would be possible, but it needs QEMM386 and that does not run on 21st century hardware. If anyone finds a way to make it work, please tell me. DESQview/X would be theoretically possible but it is tricky because it needs hardware-specific configuration.
