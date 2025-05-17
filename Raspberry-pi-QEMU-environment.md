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

355bbe0f8 (grafted, HEAD, tag: 1.20230306, tag: 1.20230106) 

imx708: Do not reset vblank to a default value

```
## build guide
### config
> make with Debug information as much as possible, enable DWARF related configs.
> make with GDB script support ( CONFIG_GDB_SCRIPT )
```
make -j12 ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=../out bcmrpi3_defconfig

make -j12 ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=../out menuconfig
make -j12 ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=../out
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=out modules -j$(nproc)
```

### Install Modules to a Temporary Directory
> This installs modules into mod_temp/lib/modules/$(KERNEL_VERSION)/
```
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=out INSTALL_MOD_PATH=mod_temp modules_install
```

### Copy Modules into Your Root Filesystem
> Assuming your Raspberry Pi root filesystem is in rasp/disk.qcow2, you need to mount or access it.
> Use guestmount (from libguestfs-tools) or loop-mount:
```
sudo apt install libguestfs-tools
guestmount -a rasp/disk.qcow2 -m /dev/sda2 --rw rasp-rootfs
```
> Then copy:
```
sudo cp -r mod_temp/lib/modules/* rasp-rootfs/lib/modules/

sudo guestunmount rasp-rootfs
```
### QEMU commnad
```
qemu-system-aarch64 \                                                                                                                          
        -s \                                                                                                                                   
        -S \                                                                                                                                   
        -machine raspi3b \                                                                                                                     
        -sd /home/jhkim/project/rasp/disk.qcow2 \                                                                                              
        -serial mon:stdio \                                                                                                                    
        -kernel /home/jhkim/project/pcd_driver/output/linux/arch/arm64/boot/Image.gz \                                                         
        -dtb /home/jhkim/project/pcd_driver/output/linux/arch/arm64/boot/dts/broadcom/bcm2710-rpi-3-b-plus.dtb \                                  
        -append "earlycon=p1011,0x3F201000 rw earlyprintk loglevel=8 console=ttyAMA0,115200 rootdelay=1 root=/dev/mmcblk0p2 rootwait modules-load=dwc2,usbnet,asix" \         -usb -device usb-mouse -device usb-kbd \                                                                                               
        -netdev user,id=net0,hostfwd=tcp::2222-:22 \                                                                                           
        -device usb-net,netdev=net0 \                                                                                                          
        -nographic 
```
