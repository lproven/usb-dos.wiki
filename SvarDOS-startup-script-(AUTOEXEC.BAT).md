This is the second of DOS's startup files.  It is **auto**matically **exec**uted on startup. It's a **bat**ch file, the DOS version of script. Thus the name: AUTO EXEC BAT.

````
@ECHO OFF
````
Do not print the lines of the script as they run.
 
````
SET DOSDIR=C:\SVARDOS
````

Special to SvarDOS: tells it what directory it's installed in.

````
PATH %DOSDIR%;c:\utils\fdedit;c:\utils\map;c:\utils\dosshell;c:\apps\msword;c:\protext;c:\ws;c:\drivers\doslfn
````

When you type a command, if it's not a built-in shell command, DOS will search first the current directory (**NOTE** this is different from Unix behaviour) then this list of directories, in this order. 

If the command wasn't a `.BAT`, `.COM` or `.EXE` file in any of them, it will reply "Bad command or file name."
  
````
REM Uncomment the line below for CDROM support
SHSUCDX /d:SVCD0001 /v
````

If you don't want an optical drive, insert `REM` at the start of this line. Saves 15-20kB of RAM. 

````
REM enable CPU power saving
lh FDAPM ADV:REG
````

When the 1st CPU core is not in use, this makes it go idle. Without this your CPU fans will run at full speed all the time.
  
````
SET LANG=EN
````

Special to SvarDOS: sets an environment variable to the desired language.

````
rem Uncomment following line for UK keyboard layout
rem lh KEYB uk,437,%DOSDIR%\KEYBOARD.SYS
````

UK keyboard layout. That's what I prefer.

````
rem Uncomment following line for VirtualBox TCP/IP support
rem lh c:\drivers\pcntpk\pcntpk int=0x60
````


Special to SvarDOS: a multi-purpose binary that loads a packet driver for the emulated network card in VirtualBOX, then binds TCP/IP to it.

It will try to acquire an IP address via DHCP _on first use._

````
lh \drivers\doskey\doskey
````

Command line history, with recall and editing using the cursor keys.

```` 
lh \drivers\ctmouse\ctmouse
````

The SvarDOS mouse driver. I may replace this as I've seen it go haywire, rendering the mouse useless.

````
SET NLSPATH=%DOSDIR%\NLS
SET DIRCMD=/O/P
SET WATTCP.CFG=%DOSDIR%
set temp=%dosdir%\temp
set tmp=%dosdir%\temp
set dircmd=/oen
PROMPT $P$G
````

Moving all the environment variables to the end of the script saves a tiny amount of RAM, as each program loaded into memory (technically called a TSR, Terminate and Stay Resident) keeps a copy of all of them as they were when it was loaded.

1. Tells DOS where to find National Language Support files.
2. Default options for the **dir**ectory **c**o**m**man**d**. Sort by name, list by page.
3. Special to SvarDOS: I think it tells the TCP/IP stack where to find DOS.
4. Set the location of the temporary-files folder.
5. As above.
6. Non-problematic bug! I have a duplicate here. Will fix when I can.
7. Sets the DOS prompt to the current path `$P` followed by a greater-than sign `$G`. 
 
````
dosshell
````

Runs the PC DOS app menu/file manager/task swapper immediately.
 
````
ver
````

After the shell is quit (Alt+F4) it shows the current DOS version.

````
mem
````

Then shows free memory.

````
ECHO.
ECHO Welcome to SvarDOS! The following commands may be useful to know.
ECHO Type 'HELP' if you need help.
ECHO 'DOSLFN' loads support for long filenames (e.g. for WordStar documentation.)
ECHO 'DOSSHELL' will reload the main menu.
````

Finally a few lines of helpful info.