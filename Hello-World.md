The First Example will show how to migrate a HelloWorld test program from aarch64 to x86-64. 
<br>
Pre-requisites:
- Workdir: /tmp
- HelloWorld binary: [hellowolrd](https://github.com/systems-nuts/hcontainer-hello)
- CRIU-het 
<br> 
On aarch64 machine: 

```
$ cd /tmp
$ git clone https://github.com/systems-nuts/hcontainer-hello.git
$ cp -r hcontainer-hello/hello . 
$ cd hello ; cp popcorn-hello_aarch64 popcorn-hello 
$ ./popcorn-hello & # you can either open another terminal or execute this program in background
$ ps -A | grep popcorn-hellp # which return the PID of the process, for example 12345
$ criu-het dump -t 12345 -arch x86-64 -j # the HelloWorld program has been dumped, copy entire directory to the target machine
$ cd .. ; scp -r hello $user@ip:/tmp
$ ssh $user@ip
```
<br>
On x86-64 machine:

```
$ cd /tmp
$ cd hello ; cp popcorn-hello_x86-64 popcorn-hello
$ criu-het restore -j # the process has been successfully restored
```