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
$ cd redis-het ; cp popcorn-redis_x86-64 popcorn-redis 
$ ./popcorn-redis &
$ ps -A | grep popcorn-redis # which return the PID of the process, for example 12345
$ ./redis-cli set popcorn nrocpop
$ criu-het dump -t 12345 --arch x86-64 -j --tcp-established
### the Redis program has been dumped, copy entire directory to the target machine
$ cd .. ; scp -r redis-het $user@ip:/tmp
$ ssh $user@ip
```
<br>
On aarch64 machine:

```
$ cd /tmp
$ cd redis-het ; cp popcorn-redis_aarch64 popcorn-redis
$ criu-het restore -j --tcp-established # the process has been successfully restored
$ ps -A|grep popcorn-redis 
$ exit # back to the x86-64 machine
```
<br>
On x86-64 machine: 

```
$ cd /tmp/redis-het
$ ./redis-cli -h $ip(aarch64 machine)  get popcorn #which will return nrocpop
```
