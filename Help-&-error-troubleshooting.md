Hey! You're currently in the **Help** section. Use the sidebar on the right to quickly jump to the question you're looking and answer to.

# General WMI behaviour
## Help, I get an error!
Here you can find **common errors of WMI**:

### Help, the C letter is already taken from another drive!
 > **ERROR: The C: letter is already taken from another drive! Fix the error, then reboot.**


This error shows up if you're **running WMI from your USB that has been assigned the letter C to**, or if **your computer contains 2 or more disks and one of them is the C: drive.** The letter C needs to be **unassigned** for WMI to work.
#### Fix

> Ok. What you're about to read is a very-dumb procedure to fix a very-dumb problem. Don't worry - from WMI 0.2.0 (I think!?) on you won't need this. It'd be a complete waste of time. So if you're using an older version, just use the latest one. Update. Just. Update.

You can fix the error this way:
1. Take 2 empty USB disks;
2. Copy `wmi.bat` on both of them;
3. Insert them in the computer you want to install Windows on;
4. Start the installation;
5. At the language screen, open a CMD prompt by pressing `Shift` and `F10` at the same time;
6. Type `C:` and press Enter;
7. Type `dir` and press Enter;
8. Read the "Volume label" line and read the name it shows (it usually is the brand or the model name);
9. Unplug the USB named like that;
10. Check for the other USB by trying to type `D:`, `E:` or `F:` (depending on how many disks you have in your PC) and once you found one containing `wmi.bat` start WMI by simply typing `wmi`

> Luckily, with the newest version, you can install Windows to any letter you want! And the best part is that Windows won't even notice...

### Help, WMI cannot find the installation medium!
 > **ERROR: Cannot find the installation medium.**


This error shows up if WMI **cannot detect the installation drive.** 

#### Fix
Try to reboot or use another device to boot the installer.

### Help, the C letter is taken from the installation drive!
 > **ERROR: The C: letter is taken from the installation drive! Fix the error and reboot.**

So, if you get this error, maybe you're booting from an USB.

You know, the preferred letter for Windows is the "C". "A" and "B" are reserved for the floppy drives, and the "D" is reserved for the DVD drive.
Then you have E, F, G and all the remaining letters.
"C" is the first letter that can be assigned to an HDD or an SSD, or basically a system drive. So, Windows prefers that letter.

But, if you boot from USB (not a floppy and not a DVD drive), the Windows Setup assigns the "C" letter to it, making it unavailable.

The letter C needs to be **unassigned** for WMI to work.

#### Fix
You can fix this error only by booting from another source (like a DVD drive, that Windows assigns the D: letter at.).
> Actually, we recently introduced a letter-selection menu that will be displayed if C letter is unavailable. This way, you will be able to choose any other letter you want (as long as it's free), and Windows won't even notice!
  
### Help, the system cannot find the file specified!
![e0019](https://user-images.githubusercontent.com/88248950/178575821-2096db7d-b3d9-4f4e-9a95-257bccfa6ec6.gif)

This error shows up as a **blinking text saying "The system cannot find the file specified"** when you try to run WMI. This happens because **WMI cannot read a temporary file stored on the USB, because the drive is detected as a dirty volume**. 

#### Fix
Try with another USB or try rebooting. 

### Help, something went wrong when applying the image!
 > **ERROR: Something went wrong when applying the image.**


This error shows up when **something goes wrong while applying Windows Image**.

#### Fix
You don't need to worry about this. WMI Rollback saves you if something wrong happens.
It fixes all the problems and it makes the disk ready again.

### Help, I can't run WMI to complete Stage 2!
 > **To complete Stage 2, please run WMI from an elevated CMD prompt.**


This error shows up when you're **running WMI to complete Stage 2 from a non-elevated CMD prompt.** 

#### Fix
Try running WMI from an elevated CMD prompt.

## Known bugs
Here you can find a description of known bugs, fixed and unfixed ones, to understand why they occur and how I managed to fix them.

If you encountered **any kind of problem, please [open a issue](https://github.com/franzageek/wmi/issues)**.
