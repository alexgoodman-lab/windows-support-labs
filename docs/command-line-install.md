# Installing Windows without the installer

[All labs](../README.md)

I wiped a Dell Pro 14 and installed Windows 11 Pro from a command prompt. I made the USB stick by hand too. The normal installer does all of this for you, so it was a good way to see what it's doing.

## How it works

| Step | Tool |
|---|---|
| Make a bootable USB stick | DiskPart, robocopy, DISM |
| Wipe and partition the laptop's drive | DiskPart |
| Copy Windows onto it | DISM |
| Make it start | BCDBoot |

```
dism /Apply-Image /ImageFile:D:\sources\install.swm /SWMFile:D:\sources\install*.swm /Index:6 /ApplyDir:W:\
bcdboot W:\Windows /s S: /f UEFI
```

`Index:6` is Windows 11 Pro. One USB stick holds all the editions, so I listed them first:

![Windows editions on the USB stick](../images/windows-editions.jpg)

## What went wrong

### The Windows file didn't fit

The USB stick has to be FAT32 to start the laptop, and FAT32 can't hold a file bigger than 4 GB. The main Windows file was 7.6 GB. I copied everything else, then split that one into two:

```
robocopy E:\ F:\ /E /XF install.wim
dism /Split-Image /ImageFile:E:\sources\install.wim /SWMFile:F:\sources\install.swm /FileSize:3800
```

Then DISM sat there for minutes with no progress bar. I didn't want to close it if it was still working, so I opened a second window and checked whether the files were growing. They were.

![The two split files on the USB stick](../images/split-image.png)

### The drive had no layout

`clean` wipes the partition table too. The startup partition needs a GPT disk, so I had to run `convert gpt` before I could make one.

![DiskPart refusing until the disk is converted to GPT](../images/diskpart-gpt.jpg)

### I can't spell "label"

`format quick fs=fat32 lable="System"` gave me "The arguments specified for this command are not valid." I deleted the partition and made it again at 260 MB, which is the safer size for newer drives, and spelled it right the second time.

### No Wi-Fi

Windows didn't come with a driver for this laptop's Wi-Fi card, and setup wouldn't continue without internet. I didn't have a network cable. I opened a command prompt with Shift + F10 and made a local account to get past it:

```
start ms-cxh:localonly
```

Then I installed Dell's Wi-Fi driver from a USB stick.

## What I learned

- Check the disk number and size **before** running `clean`. There's no undo.
- Download the network driver before you wipe the computer.
- A window that isn't saying anything might still be working. Find another way to check.
