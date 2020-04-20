The First Example will show how to migrate a HelloWorld test program from aarch64 to x86-64. 
<br>
Pre-requisites:
- Workdir: /tmp
- HelloWorld binary: [hellowolrd](https://github.com/systems-nuts/hcontainer-hello)
- CRIU-het 
<br> 
On aarch64 machine: <br>
Prepare 

```
$ cd /tmp
$ git clone https://github.com/systems-nuts/hcontainer-hello.git
$ cp -r hcontainer-hello/hello . 
$ cd hello ; cp popcorn-hello_aarch64 popcorn-hello 
```
open another shell to run this program
```
$ ./popcorn-hello 
```
back to the original shell
```
$ ps -A | grep popcorn-hellp  #which return the PID of the process, for example 12345
```
dump the application. 
```
$ criu-het dump -t 12345 --arch x86-64 -j  #the HelloWorld program has been dumped
```
copy entire directory to the target machine 
```
$ cd .. ; scp -r hello $user@ip:/tmp
```
<br>
On x86-64 machine:<br>
Go to the workdir and change the binary file

```
$ cd /tmp
$ cd hello ; cp popcorn-hello_x86-64 popcorn-hello
```
start restore the application
```
$ criu-het restore -j  #the process has been successfully restored
```