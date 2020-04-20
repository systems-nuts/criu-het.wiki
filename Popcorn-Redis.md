The Second Example will show how to migrate a Redis Server from x86-64 to aarch64.
<br>
Pre-requisites:
- Workdir: /tmp
- Redis binary: [Popcorn-redis](https://github.com/systems-nuts/hcontainer-redis)
- CRIU-het 
<br> 
On x86-64 machine: 

```
$ cd /tmp
$ git clone https://github.com/systems-nuts/hcontainer-redis.git
$ cp -r hcontainer-redis/redis-het . 
$ cd redis-het ; cp redis-server_x86-64 redis-server
$ ./redis-server --protected-mode no # it will occupy the shell
start a new shell
$ ps -A | grep redis-server # which return the PID of the process, for example 12345
$ ./redis-cli set popcorn nrocpop
$ criu-het dump -t 12345 --arch aarch64 -j --tcp-established
### the Redis program has been dumped, copy entire directory to the target machine
$ cd .. ; scp -r redis-het $user@ip:/tmp
$ ssh $user@ip
```
<br>
On aarch64 machine:

```
$ cd /tmp
$ cd redis-het ; cp redis-server_aarch64 redis-server
$ criu-het restore -j --tcp-established # the process has been successfully restored, and it will occupy current shell
start a new shell
$ ps -A|grep redis-server
# back to the x86-64 machine
```
<br>
On x86-64 machine: 

```
$ cd /tmp/redis-het
$ ./redis-cli -h $ip(aarch64 machine)  get popcorn #which will return nrocpop
```
