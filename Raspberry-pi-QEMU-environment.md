# Raspberry pi QEMU environment
## Rasp image
> Disk Image: 
> https://downloads.raspberrypi.org/raspbian/images/raspbian-2020-02-14/2020-02-13-raspbian-buster.zip

### Convert Raspberry raw image to QEMU qcow image
> todo: what is a difference between raw image and qcow image
```
qemu-img convert -f raw -O qcow2 disk.img disk.qcow2
```

### Linux kernel build environment
## repo
```
git remote -v
origin	https://github.com/raspberrypi/linux.git (fetch)
origin	https://github.com/raspberrypi/linux.git (push)

355bbe0f8 (grafted, HEAD, tag: 1.20230306, tag: 1.20230106) imx708: Do not reset vblank to a default value

```


