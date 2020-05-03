# Environment Setup
In order to use **CRIUHET**, the Linux kernel on each machine should be similarly configured. If two machines have a different kernel versions/configurations, the Cgroup setups will probably differs, which may cause the **CRIUHET** migration to fail. An example: [CRIU issues 453](https://github.com/checkpoint-restore/criu/issues/453)

In our test case we used the following with identical Cgroup configuration
- x84-64 : Linux version 4.15.0-96-generic 
- aarch64: Linux version 4.15.10 

CGROUP kernel configuration should be identical for the two Linux kernels. <br>
How to check your kernel CGROUP configuration? 
```
cat /boot/config_$YOUR_KERNEL | grep CGROUP
```
This is our test case configuration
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
CONFIG_NAMESPACES=y
```
Or you can use other ways to check the identical Cgroup setup of two machines. 
```
#check the CGROUP subsystem
ls /sys/fs/cgroup
#or through the /proc interface
cat /proc/cgroups
```
We strongly encourage to use the same kernel configuration

# Install CRIUHET 
Install **CRIUHET** on both (virtual) machines.
1. Install dependencies first
```
$ sudo apt-get update
$ sudo apt-get install -y protobuf-c-compiler libprotobuf-c-dev gcc build-essential    
bsdmainutils python git-core asciidoc make htop curl supervisor cgroup-lite libapparmor-dev libseccomp-dev   
libprotobuf-dev libaio-dev apparmor libnet1-dev protobuf-compiler python-protobuf libnl-3-dev libcap-dev
```
2. Compile an install [CRIU-het](https://github.com/systems-nuts/criu-het/blob/crit-in-criu/README.md)
```
$ git clone https://github.com/systems-nuts/criu-het.git 
$ make 
$ make install
```

# Install the test binaries
Test binaries have to be installed only on one (virtual) machine, we do this on the x86
1. Get the Popcorn [Hello World](https://github.com/systems-nuts/hcontainer-hello) binaries
```
$ git clone https://github.com/systems-nuts/hcontainer-hello.git
```
2. Get the Popcorn [Redis Server](https://github.com/systems-nuts/hcontainer-redis) binaries
```
$ git clone https://github.com/systems-nuts/hcontainer-redis.git
```

# Install Popcorn Compiler (optional)
Follow the instruction at [README](https://github.com/systems-nuts/popcorn-compiler/blob/criu/README) to install the popcorn compiler toolchain. 
The Popcorn Compiler toolchain is necessary to compile source code for heterogeneous ISA migration.

**CRIUHET** requires to fetch the the "criu" branch
```
$ git clone  https://github.com/systems-nuts/popcorn-compiler.git
$ git checkout criu 
```
**Note**: Popcorn Compiler only supports C language, Popcorn library and the program should be statically linked.
