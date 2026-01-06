# initramfs


```bash
cat /proc/partitions

major minor #block name
 8 0 67108864 sda
 8 1 1024 sda1
 8 2 67105792 sda2

# /dev/sda2   (~64 GB)

fsck -fy /dev/sda2

#/dev/sda2: FILE SYSTEM WAS MODIFIED

CTRL + D
```
