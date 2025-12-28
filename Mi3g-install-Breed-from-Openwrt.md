Instructions for those who put OpenWRT at the runoff, as I then wanted to put Breed:
1. We rock ourselves [Loader](https://4pda.to/stat/go?u=https%3A%2F%2Fbreed.hackpascal.net%2Fbreed-mt7621-xiaomi-r3g.bin&e=81144440).
2. Copy it to the device memory in any way, for example through WinSCP. I copied it to the catalog /root/.
3. We go through the sch to the router terminal and please enter commands:

Opkg update
OPkg install kmod-mtd-rw
insmod mitd-rw i_want_a_brick=1
mtd unlock /dev/mtd0
mtd -r write /root/breed-mt7621-xiaomi-r3g.bin Bootloader (indicate your way if it's different from mine)
reboot