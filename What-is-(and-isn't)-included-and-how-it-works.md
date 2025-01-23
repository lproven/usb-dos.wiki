The key is based on SvarDOS, a lightweight FOSS DOS-compatible OS that uses components from [the FreeDOS project](https://www.freedos.org/) and the kernel from DR-DOS. 

This version of SvarDOS uses the kernel created by the former [DR DOS Enhancement Project](https://web.archive.org/web/20160706205139/http://www.drdosprojects.de/), in a slightly updated [build using a simpler toolchain](https://pushbx.org/ecm/web/#projects-edrdos) built by E C Masloch and [packaged by Bernd Böckmann](https://github.com/SvarDOS/edrdos).

I have built a fairly minimal installation, with the JEMM memory manager, FreeDOS text editor, CD and mouse drivers, and some simple diagnostic tools.

# Tools included

* **Microsoft Word 5.5**

This is the penultimate version of Word for DOS. It's the first version that adopted a [Common User Access
](https://en.wikipedia.org/wiki/IBM_Common_User_Access) interface, so it's a bit clunky in places, and it might not use all the keystrokes you know, but it works. Microsoft made this version freeware in 1999 as a Y2K fix because all the older versions of Word for DOS, up to Word 5, the last release with the old in-house user interface, could not handle 4-digit years in dates. 

* **WordStar 7.0**

This is added in v1.1 thanks to SF author [Robert J. Sawyer](https://en.wikipedia.org/wiki/Robert_J._Sawyer) who packaged it for use on modern Windows and [shares the download here](https://sfwriter.com/blog/?p=5806). He's a keen user, as he [explained earlier](https://www.sfwriter.com/wordstar.htm). I [wrote about his release myself](https://www.theregister.com/2024/08/06/wordstar_7_the_last_ever/) with some history. It has some big-name admirers.

* **Arnor Protext**

This is the PC DOS version of an app that originated on the Amstrad CPC, and was recommended to me in the modern era by [Jo Walton](http://www.jowaltonbooks.com/).  It was discontinued in 1995 and the authors [made it freeware](https://www.aptanet.org/protext/). 

* **Symantec Grandview**

[Grandview for DOS](https://welcometosherwood.wordpress.com/2009/10/10/grandview/): a late-era DOS outliner with mouse support and a CUA interface. Available thanks to [John Faughnan for preserving it](http://www.faughnan.com/more/).

* **PC-Outline**

Mr Sawyer's archive includes a copy of Grandview's ancestor, the shareware PC-Outline by [Brown Bag Software](https://en.wikipedia.org/wiki/Brown_Bag_Software_v._Symantec_Corp.).
 
The latter two are examples of [outliners](http://outliners.com/default.html) which I find to be an indispensable writer's tool, especially for longer documents. 

* **Adobe Acrobat**

Acrobat Reader 1.0, the only DOS version as far as I know. Downloaded from the SvarDOS repository. This is configured for 1024x768 in 256 colours.

* **DOSLFN**

Long file name support for MS DOS, from the SvarDOS repo, thanks to [DOSLFN](http://adoxa.altervista.org/doslfn/). Included because Mr Sawyer's download contains many PDF files in its documentation. FreeDOS [has some instructions](http://home.mnet-online.de/willybilly/fdhelp-internet/en/hhstndrd/util/doslfn.htm). *Not* installed by default; load with the `doslfn` command.

# Where to find the apps

Protext and WordStar are installed in the root directory (in `C:\PROTEXT` and `C:\WS`). The other applications are in `C:\APPS`. There's a `C:\DOCS` directory for your files.

 
# Tools that are intentionally _not_ included

It intentionally does not include tools to read or write NTFS or Linux disks, nor a network stack. 

Other things intentionally left out…

## Newer apps.

* **Word 6**

Microsoft Word 6 for DOS is out there, for example on [WinWorld](https://winworldpc.com/product/microsoft-word/6x). The snag is that it is not freeware and Word is still sold.

If anyone can get written permission to redistribute it, I will be happy to add it. I prefer it. As I understand it, Microsoft policy is that a license for an newer version of a product lets you run an _older_ release. I own a boxed copy of Word 97 and a copy of Office 2000, and so on that basis I am covered.

* **WordPerfect**

WordPerfect 6.2 runs great on SvarDOS and even in graphical WYSIWYG mode it's very fast on a 21st century PC. Snag: [Wordperfect is still on sale](https://www.wordperfect.com/en/). 

Again, if you can get written permission from Corel, I'd love to. Let me know.

* **XyWrite**

Some people say this was the best DOS-era wordprocessor. The snag is that as far as I can tell it was never shareware, and a descendant of the company is still around, selling a modernised Windows app, [Nota Bene](https://www.notabene.com/).

* **Other apps?**

If it's in the [FreeDOS Repo](https://clasqm.github.io/freedos-repo/) I will be happy to include it. Other stuff from long-gone companies: maybe. Contact me.   

## Other omitted functionality

* **More sophisticated memory management**

I have tested QEMM386 and the now-FOSS [386Max](https://github.com/sudleyplace/386MAX). Sadly I find they fail to start correctly on bare metal on any 21st century computer I've tried.

I have done little memory optimisation, because if I do that, it will result in the key failing to boot on most computers. If it starts but does not _complete_ booting, you can press and hold the `Shift` key during bootup, or press F5, and it will skip the two DOS config files. It should work but you will have no mouse and not much free memory. 

* **Networking components**

That is perfectly doable, and I've had DOS on 21st century networks, _but_ DOS barely speaks TCP/IP, it can't connect to wireless networks at all, and it takes a lot of RAM. 

This is booting from USB. To get files off, reboot the PC, remove the key, load your normal OS and put the key in. Copy the desired files on or off. _Much_ quicker and easier.

* **NTFS or Linux partition support**

Also possible. Here is why not: it also eats memory, could risk damaging your drive, won't work with encryption or NVMe or anything fancy like that. Just insert the key in the relevant machine and let your OS read it. It's FAT format; everything can read FAT.

* **DOS USB drivers**

Boot from a USB key and BIOS or UEFI-with-CSM firmware fakes a hard disk for DOS in a compatible way. No need. If you need another USB drive, try booting with both connected at once. If you need other USB peripherals, ensure they're connected before you turn on and the BIOS _might_ configure them for you. Depends on the make, model and firmware version.

USB does not work well on DOS. If the firmware can't make your device work, e.g. a mouse, I strongly suggest getting a PS/2 device or something else 20th century style. If that means you need a different PC -- well, this will run on very old kit. It won't cost you much.

* **Bluetooth or other modern driver support**

On DOS? **LOL** Yeah, _right._

* **Music player**

Can be done, but much too hard. Just get a radio or some other hardware music player. Multitasks with everything.
 
# See also

[[Known restrictions and limitations]].