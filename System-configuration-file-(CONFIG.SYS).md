DOS has 2 main files that configure the OS. 

This is the first. It must be called `C:\CONFIG.SYS` and it can't be anywhere else than the root directory of the startup drive.

It's not a script; DOS runs this automatically on startup. 

````
; SvarDOS kernel configuration

; highest allowed drive letter
LASTDRIVE=Z
````
This sets how many drive letters DOS reserves space for. Z is the maximum. You need `A:`, `B:` and if there's a fixed disk, `D:` as a minimum. If you want to add a second drive or partition, or an optical drive, you need at least up to `E:`. 

Lowering this letter saves a tiny bit of memory. Don't bother.

````
; max. number of files that programs are allowed to open simultaneously
FILES=25
````

In principle this is a modest number. More may be needed for things like fancy multitasking environments such as Windows, DESQview, GEOS or others.

````  
; XMS memory driver
DEVICE=C:\SVARDOS\HIMEMX.EXE
````

This is the SvarDOS equivalent of `HIMEM.SYS` in MS-DOS or Windows 3.x.

````
; EMS driver

device=c:\drivers\jemm\jemm386.exe frame=none ram
````

This is a very modest config. I tell it to create Expanded memory and assign any unallocated space above 640 kB but below 1024 kB as Upper Memory Blocks. I do not assign a Page Frame to make more UMBs available. One user reports this prevents EMS from being accessible.

You can manually add regions of memory here. E.g. add to the end: `I=B000-B7FF` to map the VGA _monochrome_ framebuffer as an upper memory block. This works but if you type `MODE MONO` to go into black and white VGA mode, DOS will crash.

You can use a tool such as Microsoft MSD or Quarterdeck Manifest (`MFT.EXE`) to manually fine more unallocated blocks and map them. But if you get it wrong and map RAM over ROM, DOS will crash on boot.

````
; try moving DOS to upper memory, then to high memory
DOS=UMB,HIGH
````

What the comment says: if it can, it places the DOS kernel in an upper memory block; if it can't, it goes in the High Memory Area, the HMA, which is the 64 kB block from 1024 kB on upwards. 

````
; command interpreter (shell) location and environment size
SHELL=C:\COMMAND.COM /E:512 /P
```
The command shell is kept in the root directory, it has half a kB of space for environment variables, and it will be Persistent, i.e. stay in RAM when programs are loaded.

````
; NLS configuration
COUNTRY=044,437,C:\SVARDOS\COUNTRY.SYS
````

Sets the code page to UK English, so you get a £ symbol.

````
; CD-ROM driver initialization
DEVICEhigh=C:\DRIVERS\VIDECDD\VIDE-CDD.SYS /D:SVCD0001
````

This is the SvarDOS EIDE/PATA optical drive device driver. Seems to work on my Thinkpads.
