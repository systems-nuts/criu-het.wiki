## Environment
<t>In order to use the H-Container smoothly, the kernel version of each machine should be the close. If two machine has a different kernel version, the Cgroup setup could be different, which may cause the CRIU migration to fail. An example: [CRIU issues 453](https://github.com/checkpoint-restore/criu/issues/453)
<br><br> In our test case:
- x84-64 : Linux version 4.15.0-96-generic 
- aarch64: Linux version 4.15.10 

## CRIU-het  
Please install CRIU-het on both machines that going to be used for heterogeneous migration
1. Dependency 
```
$ sudo apt-get update ; sudo apt-get install -y protobuf-c-compiler libprotobuf-c-dev gcc build-essential    
bsdmainutils python git-core asciidoc make htop curl supervisor cgroup-lite libapparmor-dev libseccomp-dev   
libprotobuf-dev libaio-dev apparmor libnet1-dev protobuf-compiler python-protobuf libnl-3-dev libcap-dev
```
2. Install and Compile [CRIU-het](https://github.com/systems-nuts/criu-het/blob/crit-in-criu/README.md)
```
$ git clone https://github.com/systems-nuts/criu-het.git 
$ make 
$ make install
```
## Test Binary 
Only host machine needs to install the test binary. 
1. Popcorn [Hello World](https://github.com/systems-nuts/hcontainer-hello)
```
$ git clone https://github.com/systems-nuts/hcontainer-hello.git
```
2. Popcorn [Redis Server](https://github.com/systems-nuts/hcontainer-redis)
```
$ git clone https://github.com/systems-nuts/hcontainer-redis.git
```
## Popcorn-Compiler (optional)
Check the [README](https://github.com/systems-nuts/popcorn-compiler/blob/criu/README) about how to install the popcorn compiler toolchain.<br> With Popcorn Compiler toolchain, you can use your own program to do heterogeneous migration
```
$ git clone  https://github.com/systems-nuts/popcorn-compiler.git
$ git checkout criu 
```
**Note**: Popcorn Compiler only supports C language and Popcorn library and the program should be statically linked.
