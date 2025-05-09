# QEMU ARM64 based kernel device driver test environment
> 1. QEMU ARCH64
> * qemu-system-arm64 
> 2. QEMU Kenrel
```
git clone origin git://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git 
git checkout 3d7cb6b04c3f3115719235cc6866b103 ( tag: v5.19 )

make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=../out defconfig
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- O=../out menuconfig

```
> kernel config 

> CONFIG_DEBUG_INFO=y
> CONFIG_DEBUG_INFO_DWARF4=y         # (or DWARF5, if supported)
> CONFIG_GDB_SCRIPTS=y