You can set up VMs using x86 and ARM images built from scratch as follows.

Prerequisites
-------------

Download Ubuntu iso for both architectures.

X86: ubuntu-16.04.6-server-amd64.iso
```
wget http://releases.ubuntu.com/16.04/ubuntu-16.04.6-server-amd64.iso
```
ARM: ubuntu-16.04.4-server-arm64.iso and QEMU_EFI.fd
```
wget http://cdimage.ubuntu.com/releases/16.04/release/ubuntu-16.04.4-server-arm64.iso
wget http://releases.linaro.org/reference-platform/enterprise/16.12/uefi/release/qemu64/QEMU_EFI.fd
```

Build an x86 image
------------------

- Create x86 image hard disk 
```
qemu-img create x86.img 10G
```
- Download the ubuntu iso img 
```
wget http://releases.ubuntu.com/16.04/ubuntu-16.04.6-server-amd64.iso
```
- Boot the image 
```
qemu-system-x86_64 --enable-kvm -m 2046 -smp 8 -boot d -cdrom ubuntu-16.04.6-server-i386.iso -hda x86.img
```
- Config the VM
After built the ubuntu image, you can use the following command to launch the VM. 
**First you need config grub, then you can use qemu nographic feature to launch**
```
vim /etc/default/grub
GRUB_CMDLINE_LINUX="console=ttyS0"
update-grub
```
```
qemu-system-x86_64 --enable-kvm -m 2046 -smp 8 -hda x86.img -netdev tap,id=xxx,ifname=tap0 -device e1000,netdev=xxx,mac=52:54:00:12:34:59 --nographic
```
- Config nameserver and network
```
vim /etc/network/interfaces
/etc/init.d/networking restart
vim /etc/resolve.conf
```

Build an aarch64 image
----------------------

- Create arm image hard disk 
```
qemu-img create arm.img 10G
```
- Download the ubuntu iso and uefi 
```
wget http://cdimage.ubuntu.com/releases/16.04/release/ubuntu-16.04.4-server-arm64.iso
wget http://releases.linaro.org/reference-platform/enterprise/16.12/uefi/release/qemu64/QEMU_EFI.fd
```
- Boot the image 
```
qemu-system-aarch64 -cpu cortex-a57 -smp 8 -m 2048 -M virt -bios QEMU_EFI.fd -drive if=none,file=ubuntu-16.04.4-server-arm64.iso,id=cdrom,media=cdrom -device virtio-scsi-device -device scsi-cd,drive=cdrom -drive if=none,file=arm.img,id=hd0 -device virtio-blk-device,drive=hd0
```

- Config the kernel
After built the ubuntu image, you can use the following command to launch the VM. 
**First you need config grub, then you can use qemu nographic feature**
```
vim /etc/default/grub
GRUB_CMDLINE_LINUX="console=ttyS0"
update-grub
```
```
qemu-system-aarch64 -cpu cortex-a57 -smp 8 -m 2048 -M virt -bios QEMU_EFI.fd -drive if=none,file=arm.img,id=hd0 -device virtio-blk-device,drive=hd0 -netdev tap,id=xxx,ifname=tap1 -device e1000,netdev=xxx,mac=52:54:00:12:34:60 --nographic
```
- Config nameserver and network
```
vim /etc/network/interfaces
/etc/init.d/networking restart
vim /etc/resolve.conf
```