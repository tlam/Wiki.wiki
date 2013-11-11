1. Install Windows 7 on `/dev/sda`
1. Create the [Windows system repair disk](http://pcsupport.about.com/od/windows7/ht/system-repair-disc-windows-7.htm)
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

### References

* http://superuser.com/questions/241739/windows-7-cannot-boot-bootrec-reports-fs-not-found-or-corrupt
* http://www.tomshardware.com/news/win7-windows-7-mbr,10036.html
* http://pcsupport.about.com/od/toolsofthetrade/ss/windows-7-startup-repair_10.htm