# Welcome to the camkes-vm wiki!

## How to mount QEMU disk image
See details on: http://www.randomhacks.co.uk/how-to-mount-a-qcow2-disk-image-on-ubuntu/

```
sudo modprobe nbd max_part=8
sudo qemu-nbd --connect=/dev/nbd0 /absolute/path/to/disk/image
sudo fdisk /dev/nbd0 -l # check the parititons
sudo mount /dev/nbd0p1 /tmp/somepoint/
```

Unmount with:
```
sudo umount /tmp/somepoint/
sudo qemu-nbd --disconnect /dev/nbd0
```



