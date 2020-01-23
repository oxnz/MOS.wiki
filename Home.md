Welcome to the MOS wiki!

## Bochs

```shell
sudo apt-get install bochs-sdl
# dump default config to bochs.conf
# bochs -> option 4 Save options to -> Bochs.conf
cat bochs.conf
display_library: sdl
ata0-master: type=disk, path=xos.img, mode=flat, cylinders=2080, heads=16, spt=63
boot: disk
bochs -qf bochs/config -log bochs/std.log
```

### Disk Image

Sectors = Cylinders * Heads * SectorsPerTrack

```shell
# create image of size: 10M = 20 * 16 * 63
dd if=/dev/zero of=disk.img bs=512 count=20480
# alt: bximage
fdisk disk.img
Command (m for help): p

Disk disk.img: 9.9 MiB, 10321920 bytes, 20160 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x2e422648

Command (m for help): n
Partition type
   p   primary (0 primary, 0 extended, 4 free)
   e   extended (container for logical partitions)
Select (default p): 

Using default response p.
Partition number (1-4, default 1): 
First sector (2048-20159, default 2048): 
Last sector, +sectors or +size{K,M,G,T,P} (2048-20159, default 20159): 

Created a new partition 1 of type 'Linux' and of size 8.9 MiB.

Command (m for help): t
Selected partition 1
Hex code (type L to list all codes): c
Changed type of partition 'Linux' to 'W95 FAT32 (LBA)'.

Command (m for help): w
The partition table has been altered.
Syncing disks.
# losetup -f # Find the first unused loop device and print its name
# mount
sudo sudo losetup -fP disk.img
losetup --list
```

## References

* [bochs configuration](http://bochs.sourceforge.net/doc/docbook/user/bochsrc.html)
* https://superuser.com/questions/830733/how-to-build-an-sd-card-image-without-an-sd-card
* https://adayinthelifeof.nl/2011/10/11/creating-partitioned-virtual-disk-images/