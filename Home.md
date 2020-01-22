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
dd if=/dev/zero of=os.img bs=512 count=20480
# alt: bximage
fdisk -luc os.img
```




## References

* [bochs configuration](http://bochs.sourceforge.net/doc/docbook/user/bochsrc.html)
