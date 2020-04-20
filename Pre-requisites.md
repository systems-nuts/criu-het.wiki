## Environment
<t>In order to use the H-Container smoothly, the kernel version of each machine should be the close. If two machine has a different kernel version, the Cgroup setup could be different, which may cause the CRIU migration to fail. An example: [CRIU issues 453](https://github.com/checkpoint-restore/criu/issues/453)
<br><br> In our test case:
- x84-64 : Linux version 4.15.0-96-generic 
- aarch64: Linux version 4.15.10 

## CRIU-het  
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
1. Popcorn [Hello World](https://github.com/systems-nuts/hcontainer-hello)
```
$ git clone https://github.com/systems-nuts/hcontainer-hello.git
```
2. Popcorn [Redis Server](https://github.com/systems-nuts/hcontainer-redis)
```
$ git clone https://github.com/systems-nuts/hcontainer-redis.git
```
## Popcorn-Compiler (optional)
check the [README](https://github.com/systems-nuts/popcorn-compiler/blob/criu/README) about how to install the popcorn compiler toolchain. 
```
$ git clone  https://github.com/systems-nuts/popcorn-compiler.git
$ git checkout criu 
```
## More
1. We provide a [H-Container Tutorial](https://github.com/systems-nuts/hcontainer-tutorial) based on Docker 
2. We provede a test script of [Redis Server Migration On AWS](https://github.com/systems-nuts/hcontainer-redis-aws)
3. H-Container [Paper](https://dl.acm.org/doi/10.1145/3381052.3381321) 