Yo! Welcome to the FAQ page.
Use the menu on the right to jump to the question you have.

# General
## Who are you? Who tf am I giving my computer access to?
Hi! I'm FranzaGeek and I'm from Italy. I love making little programs like WMI or Lambda to help people doing things more easily.

And btw the only one that has access to your computer is you and only you. WMI is just a script that executes all the commands to get Windows up and running on your PC.
I can't have any of your information, since WMI is just a little and dumb Batch script. 
So, you're safe!
## Why is WMI development so freaking slow?
I adopt a revision method of my softwares which can take very long sometimes. First, after publishing a new version, I take a 1-week break to focus on my other thoughts and think about future ideas.
Then, I write down my ideas for a next version of that software and how I want it to work.
After that, I inspect meticulously every line of my code and try it another time modifying it a bit to catch all the errors and bugs. So I try to figure out a way to fix them and I run the code another time. If the new code is working fine, I start from there to add the ideas I wrote down earlier. Once I did that, I try to run the code and see if all is working properly. Then I run some final tests to test the reliability of the new version and I publish it.
## Why did you created WMI? Do you think it will be popular?
First, I created WMI 0.1 during the period I got Covid. I was finding a method to install Windows 10 via command-line, and I chose to create a basic program to do it, by executing one-by-one the commands to install Windows manually. I still have that program, but it is like very buggy and not user-friendly. You would see a bunch of commands one after the other, with no text explaining what the heck are they doing. It was just to test if a Batch file could install Windows with no problems. And it worked.

After that, I spent 1 or 2 weeks to figure out how to make that Batch file more user-friendly and reliable. And, another week later, I published Windows Manual Installer 0.1.0. I thought it would be cool as an experiment.

And second, no, I don't think this will be popular: who tf would need a Batch, ugly, text-based, uncomplete Windows installer?

# Existing Features
##  What are the differences between the BIOS and the UEFI version?
As you might, or might not know, BIOS and UEFI are two different things.

### Basic knowledge of BIOS and UEFI
BIOS, or Basic Input Output System, is an old piece of software, which starts before anything else in your computer. It test all the hardware, and then boots to your OS. After running the POST, or Power On Self Test, it reads the Master Boot Record (MBR). The MBR is the information located in the first sector of a disk. It identifies where the OS is, and then starts it.
BIOS is more than 20 years old now, and it's full of limitations: one of them is the use of MBR which supports only disks up to 2TB with a maximum of 4 partitions. 

That's why UEFI (Unified Extensible Firmware Interface) replaced BIOS, in the following years, allowing disks up to 8ZB and 128 partitions to be used 
to host an OS.
The problem is that UEFI doesn't use MBR anymore: it uses GPT, a different method to locate the OS and start it. The OS can be started by the EFI partition, containing all the info of the OS and where to find it.

You see it? Wait, you don't? Maybe I explained in the wrong way. The main thing is that MBR and GPT, or BIOS and UEFI systems need different methods to boot an OS. That's why WMI has 2 versions.

### BIOS version
In the BIOS version, the disk gets converted to MBR and formatted using NTFS. Then, a little system-reserved partition is created to contain all the BIOS boot files.

### UEFI version
In the UEFI one, the things are a bit more complicated: first, the disk is converted in GPT, then the EFI partition is created and formatted using FAT32.
The rest of the disk is formatted using NTFS and then the UEFI boot files are created in the EFI partition.

As you see, there's no way to create an universal way to use WMI both on BIOS and UEFI systems, so I created 2 separate versions of it.

If you need to install Windows 8.1 or 10 in VirtualBox or VMware, you have to use the BIOS version if you don't enable the option "EFI" in the machine's settings. 
But if you want to install Windows 11, you will have to use WMI UEFI in any case: Windows 11 doesn't support BIOS.

## WMI Rollback? Never heard of it
No, don't worry!
WMI Rollback is a small piece of software embedded with WMI 0.2.0 and later. It prevents your HDD from getting corrupted when encountering errors during the setup process a.k.a Stage 0.

It reverts all the changes made to the disk you selected for the installation, getting it ready again for a next installation.

WMI Rollback 0.1.0 UEFI edition doesn't support the use of WMI after the formatting process: this means that if you encountered an error and WMI Rollback formatted your disk, you can only use it again by installing Windows with the default installer (the classic one).
We will try to fix the problem in the next versions.

# Planned Features
## Do you plan to make WMI able to install Windows on a single partition instead of the entire disk?
Sure I do. I'm currently figuring out a method to do that. You'll see what I have in mind in the next few versions.
## Do you plan to merge the BIOS and the UEFI version?
Yes, I do. I do not have any valid idea in my mind right now, but in the future i'll try to create a method to successfully install Windows on a UEFI and a BIOS system both from a single WMI version.
## Do you plan to add a GUI to WMI?
As long as WMI will be coded in Batch, no. Even if the options to make a GUI in Batch are a lot (Button Function and MenuBar function by KVC, BatBox.exe etc.), almost no one of them can be used in WMI. 

We have to remember that the Windows setup is just a Windows PE environment without any system disk. And because of this, no one of the functions needed to make a GUI in Batch are supported in Windows PE.

I would have to rewrite them from scratch adapting to the very few resources and features of Windows PE. It would not be worth the effort.
## Do you plan to swich from Batch to a _real_ programming language?
Yes, I do! For now, I think Batch is the best option: I code in Batch for more than 7 years, and I know how to do basically everything in Batch.
I'm currently learning a bunch of other programming languages, but at the moment I don't feel comfortable to port WMI to them. Maybe in the future, but not for now. I have to feel more confident using those programming languages.
## Do you plan to make WMI multilingual?
Yes, but this is not my priority at the moment. I think I'll do that after publishing the first stable release of WMI. For now, WMI is still a beta.
## Do you plan to add more features and options to WMI Rollback?
Yes, I am. I'm currently doing this. You'll see the changes in the next versions.


# General WMI behaviour
## Help, I get an error!
Here you can find **common errors of WMI**:

### Help, the C letter is already taken from another drive!
 > **ERROR: The C: letter is already taken from another drive! Fix the error, then reboot.**


This error shows up if you're **running WMI from your USB that has been assigned the letter C to**, or if **your computer contains 2 or more disks and one of them is the C: drive.** The letter C needs to be **unassigned** for WMI to work.
#### Fix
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
It's like a doctor: it fixes all the problems and it makes the disk ready again.

### Help, I can't run WMI to complete Stage 2!
 > **To complete Stage 2, please run WMI from an elevated CMD prompt.**


This error shows up when you're **running WMI to complete Stage 2 from a non-elevated CMD prompt.** 

#### Fix
Try running WMI from an elevated CMD prompt.


If you encountered **any kind of problem, please [open a issue](https://github.com/franzageek/wmi/issues)**.

# General Help

