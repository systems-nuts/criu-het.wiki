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

Build a x86 Image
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
#Following is an example setup. make sure address is in the same LAN with your host machine
#the $net_interface can be observed by command ifconfig
#    iface $net_interface inet static  
#        address 10.4.4.100
#        netmask 255.255.255.0

/etc/init.d/networking restart 
#Restart the network service

vim /etc/resolve.conf
#Following is an example setup
#If your DNS server support DDNS, otherwise please check your DNS server
#    nameserver  8.8.8.8

route add default gw $gateway
#Following is an example, this will add a gateway.
#For example, if your gateway is 10.4.4.1, and the host is 10.4.4.2
#VM x86 is 10.4.4.100, VM arm is 10.4.4.101
#route add default gw 10.4.4.1
```

Build an aarch64 Image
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
#Following is an example setup. make sure address is in the same LAN with your host machine
#the $net_interface can be observed by command ifconfig
#    iface $net_interface inet static  
#        address 10.4.4.101
#        netmask 255.255.255.0

/etc/init.d/networking restart 
#Restart the network service

vim /etc/resolve.conf
#Following is an example setup
#If your DNS server support DDNS, otherwise please check your DNS server
#    nameserver  8.8.8.8

route add default gw $gateway
#Following is an example, this will add a gateway.
#For example, if your gateway is 10.4.4.1, and the host is 10.4.4.2
#VM x86 is 10.4.4.100, VM arm is 10.4.4.101
#route add default gw 10.4.4.1
```

# Kernel Installation
Once your VM is set up, it is possible that the original kernel may not support migration between two machines. Thus, to compile and install the same or closer version kernel on both VM is important. (H-Container doesn't require equivalent kernel on both side, but different kernel may cause migration to fail)<br>

If you also would like to try the [Popcorn Linux project](http://www.popcornlinux.org/), check [Popcorn kernel](https://github.com/systems-nuts/popcorn-kernel/wiki)

If you only want to try H-Container, a vanilla kernel would be fine.  
```
wget https://cdn.kernel.org/pub/linux/kernel/v4.x/linux-4.14.178.tar.xz
tar -xzvf linux-4.14.178.tar.xz
cd linux-4.14.178
make defconfig
make
make modules_install 
make install
```
**Note:** Please use default configuration on both VM, but if you would like to alter some configurations, please be sure the CGROUP configuration of both VM should be equivalent. <br><br>
The CGROUP configuration should be equivalent.
```
CONFIG_CGROUPS=y
CONFIG_BLK_CGROUP=y
CONFIG_CGROUP_WRITEBACK=y
CONFIG_CGROUP_SCHED=y
CONFIG_CGROUP_PIDS=y
CONFIG_CGROUP_RDMA=y
CONFIG_CGROUP_FREEZER=y
CONFIG_CGROUP_HUGETLB=y
CONFIG_CGROUP_DEVICE=y
CONFIG_CGROUP_CPUACCT=y
CONFIG_CGROUP_PERF=y
CONFIG_CGROUP_BPF=y
CONFIG_SOCK_CGROUP_DATA=y
CONFIG_NETFILTER_XT_MATCH_CGROUP=m
CONFIG_NET_CLS_CGROUP=m
CONFIG_CGROUP_NET_PRIO=y
CONFIG_CGROUP_NET_CLASSID=y
```
**More info:** please check [CRIU issues453](https://github.com/checkpoint-restore/criu/issues/453#issuecomment-373208231) and [CRIU CGROUP](https://criu.org/CGroups)
