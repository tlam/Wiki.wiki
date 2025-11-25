## Dual Boot Win 11

Ubuntu will boot first from the bios.
- In the bios, ensure that `Fast Boot` is disabled

If the above still give `hd0,gpt3 not found` for Windows boot, try:

1. Boot the computer with the Windows UEFI USB stick
1. Select `Repair your computer` > `Troubleshoot` > `Advanced options` > `Command Prompt`
1. Find your windows disk, the EFI partition and assign it a letter that is not used. The following assumes windows is on disk 0 and the EFI partition is on 2.

    ```
    diskpart
    list disk
    select disk 0
    list volume
    select volume 2
    assign letter=g
    ```
1. Go back to the command prompt and run

    ```
    cd /d g:\EFI\Microsoft\Boot
    bootrec /fixboot
    bcdboot C:\windows /s g:
1. Remove the Windows USB and reboot

## Dual Boot Win 10

1. If Windows is still legacy mode, [convert to UEFI](https://answers.microsoft.com/en-us/windows/forum/all/convert-an-existing-windows-10-installation-from/aa8c2de3-460b-4a8c-b30b-641405f800d7) if possible.
1. Boot to the Recovery environment. On the Lock screen, press and hold the Shift key while choosing Restart from the Power menu. Continue pressing the shift key until you see the Windows Recovery environment, asking you to select an option. 
1. Click Troubleshoot>Advanced options>Command Prompt.
```
mbr2gpt.exe /validate
mbr2gpt.exe /convert
```
1. If the above returns `Failed to retrieve geometry`, find the disk id in disk management and run:
```
mbr2gpt.exe /disk:0 /validate
type x:\setupact.log | more
```
1. In the bios, move the UEFI windows icon to first
1. In Ubuntu, re-configure grub:
```
sudo os-prober
sudo update-grub
```

## Dual Boot Win 7

1. Install Windows 7 on `/dev/sda`
1. Create the Windows system repair disk after inserting a blank disk:

        Click Start > All Programs > Maintenance > Create a System Repair Disc 
1. Install Ubuntu on `/dev/sdb` with the recommended install.  At this point, grub will be installed on `/dev/sdb` and windows might not boot anymore.
1. Use [Boot Repair](https://help.ubuntu.com/community/Boot-Repair#Getting_Boot-Repair) to move grub from `/dev/sdb` to `/dev/sda`.
    1. Boot Repair might not work, you will have to create an unformatted partition.
    1. Boot Ubuntu from the USB, start Parted to create the partition
    1. The partition is > 1MB, unformatted with a `bios_grub` flag.
    1. Reduce the largest partition by 10MB and apply the change.
    1. Apply the above settings to the new partition
1. [Move grub](http://askubuntu.com/questions/133725/cant-boot-windows-7-after-installing-ubuntu-12-04-lts) from `/dev/sdb` to `/dev/sda`.
1. Grub will work at this point but only Ubuntu will be available from the menu.
1. Attempt to fix the Win7 boot with the system repair disk.
    1. You might get [error message](http://answers.microsoft.com/en-us/windows/forum/windows_7-system/this-version-of-system-recovery-options-is-not/16d5d1e6-b383-451f-8bfe-c7501c582fe0):

            This version of System Recovery Options is not compatible with the version of windows you are trying to repair. Try using a recovery disc that is compatible with this version of windows.
    1. The above might happen if you are using two different hard drives for your OS.
    1. Go to the bios > Advanced Mode > Boot tab.  Scroll down to `Hard Drive BBS Priorities`.  Make sure that the hard drive containing Windows starts is first.  Save your changes.
1. System repair disk should load now and try to repair your PC at the command line.
1. Follow the instructions as explained [here](http://superuser.com/questions/241739/windows-7-cannot-boot-bootrec-reports-fs-not-found-or-corrupt):

        C:\> diskpart
        DISKPART> select disk 0
        DISKPART> select partition 0
        DISKPART> active
        DISKPART> extend filesystem
        DISKPART> exit
        C:\> bootrec /rebuildbcd
    The index still starts at 0 on Windows.  You can view the disk and partition list by typing `disk list` and `partition list` after selecting a disk.
1. Reboot and go to Ubuntu on your 2nd hard drive.  Try the following to see if Windows can be picked up by grub:

        sudo os-prober
        sudo update-grub
1. If Windows is still not there, go back to the Windows recovery disk and this time, click on `Startup Repair` in the `System Recovery Options` as explained [here](http://www.tomshardware.com/news/win7-windows-7-mbr,10036.html).
1. Go back to Ubuntu and run:

        sudo os-prober
        sudo update-grub
    Windows should hopefully be in your grub list.