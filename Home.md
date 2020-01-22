Welcome to the MOS wiki!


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

## References

* [bochs configuration](http://bochs.sourceforge.net/doc/docbook/user/bochsrc.html)
