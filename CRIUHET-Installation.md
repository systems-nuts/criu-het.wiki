# Environment Setup
In order to use **CRIUHET**, the Linux kernel on each machine should be similarly configured. If two machines have different kernel versions/configurations, the Cgroup setups will probably differ, which may cause a **CRIUHET** migration to fail. This is true also for vanilla **CRIU**, see for example: [CRIU issues 453](https://github.com/checkpoint-restore/criu/issues/453)

In our test case we used the following Linux kernel versions with identical Cgroup configuration:
- x84-64 : Linux version 4.15.0-96-generic 
- aarch64: Linux version 4.15.10 

Th Cgroup configuration of each Linux kernel can be checked in several ways. The easiest, is to cat the content of your Linux kernel configuration grepping for the CGROUP string:
```
cat /boot/config_$YOUR_KERNEL | grep CGROUP
```

Another way to check the Cgroup configuration is to use /proc or /sys as shown below:
```
#check the CGROUP subsystem
ls /sys/fs/cgroup
#or through the /proc interface
cat /proc/cgroups
```
We strongly encourage to use the same Cgroup kernel configuration. If the configuration is different, please refer to [[Build your own VM|Build Your Own VM]] page for instructions on how to recompile and reinstall the Linux kernel.

# Install CRIUHET 
Install **CRIUHET** on both (virtual) machines.
1. Install dependencies first
```
$ sudo apt-get update
$ sudo apt-get install -y protobuf-c-compiler libprotobuf-c-dev gcc build-essential    
bsdmainutils python git-core asciidoc make htop curl supervisor cgroup-lite libapparmor-dev libseccomp-dev   
libprotobuf-dev libaio-dev apparmor libnet1-dev protobuf-compiler python-protobuf libnl-3-dev libcap-dev
```
2. Compile and install [CRIU-het](https://github.com/systems-nuts/criu-het/blob/crit-in-criu/README.md)
```
$ git clone https://github.com/systems-nuts/criu-het.git 
$ cd criu-het
$ git checkout heterogeneous-simplified
$ make 
$ make install
```
# Install CRIUHET in Ubuntu 20.04 LTS 

1. requirement: gcc-7 (optional) **gcc-9 will generate warnings and will be treated as error, for easy compile please choose gcc-7 or change the compile option**
```
$ sudo apt-get install gcc-7
```
2. Install dependencies first
```
$ sudo apt-get update
$ sudo apt-get install -y protobuf-c-compiler libprotobuf-c-dev gcc build-essential    
bsdmainutils python git-core asciidoc make htop curl supervisor cgroup-lite libapparmor-dev libseccomp-dev   
libprotobuf-dev libaio-dev apparmor libnet1-dev protobuf-compiler python-protobuf libnl-3-dev libcap-dev
```
3. Install pip2 in Ubuntu 20.04 refer to [pip](https://linuxize.com/post/how-to-install-pip-on-ubuntu-20.04/ )

4. Install Python dependencies
```
$ apt-get install python-dev  build-essential libssl-dev libffi-dev  libxml2-dev libxslt1-dev zlib1g-dev 
$ pip install ipaddress 
$ pip install pyfastcopy 
```
5. Compile and install [CRIU-het](https://github.com/systems-nuts/criu-het/blob/crit-in-criu/README.md)
```
$ git clone https://github.com/systems-nuts/criu-het.git 
$ cd criu-het
$ git checkout heterogeneous-simplified 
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

# Setup a Shared File System (optional)
In order to simplify checkpoint/restore migration, which require checkpoint image files to be transferred between two machines, it is recommended to setup a shared file system between the machines involved in the application migration. Any shared/distributed/network file system can be used. The checkpoint should be saved on a directory mounted on the shared file system.
