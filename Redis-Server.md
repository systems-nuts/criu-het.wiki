The Second Example will show how to migrate a Redis Server from x86-64 to aarch64.
<br>
Pre-requisites:
- Workdir: /tmp
- Redis binary: [Popcorn-redis](https://github.com/systems-nuts/hcontainer-redis)
- CRIU-het 
<br> 
On x86-64 machine: <br>
Prepare

```
$ cd /tmp
$ git clone https://github.com/systems-nuts/hcontainer-redis.git
$ cp -r hcontainer-redis/redis-het . 
$ cd redis-het ; cp redis-server_x86-64 redis-server
```
starting application on another shell<be>  
_[--protected-mode no](https://redis.io/topics/security)_ is using when redis need receive request from another machine
```
$ ./redis-server --protected-mode no 
```
back to the original shell
```
$ ps -A | grep redis-server # which return the PID of the process, for example 12345
```
Use redis-cli to set a key-value, popcorn -> nrocpop, we can check the integrity of this value after migration
```
$ ./redis-cli set popcorn nrocpop
```
dump the application<br>
_[--tcp-established](https://criu.org/Advanced_usage#TCP_connections)_ is using when dumping and restoring an application having an opened TCP connection.
```
$ criu-het dump -t 12345 --arch aarch64 -j --tcp-established # the Redis program has been dumped
```
copy the entire directory to the target machine
```
$ cd .. ; scp -r redis-het $user@ip:/tmp
$ ssh $user@ip
```
<br>
On aarch64 machine:<br>
go to the workdir and change the binary file

```
$ cd /tmp
$ cd redis-het ; cp redis-server_aarch64 redis-server
```
starting restore the application
```
$ criu-het restore -j --tcp-established # the process has been successfully restored, and it will occupy current shell
```
start a new shell on aarch machine (optional)
```
$ ps -A|grep redis-server  # A running Redis server can be observed.
```
<br>
back to x86-64 machine: 

go to workdir
```
$ cd /tmp/redis-het
```
using redis-cli to connect the restored Redis server in aarch64 machine<br>
"-h" flag following the Redis server host IP. <br> "get" will return the value of key(popcorn)
```
$ ./redis-cli -h $ip(aarch64 machine) get popcorn # this will return "nrocpop"
```
