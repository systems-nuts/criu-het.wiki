
**CRIUHET** supports CRIU's pre-copy live migration. Here we are going to explain how to perform live migration.

It is worth mentioning that this example is an ideal situation (there are no memory change after pre-dump). Since the aarch64 doesn't support [Memory changes tracking](https://criu.org/Memory_changes_tracking), the live migration current only works from an x86 machine to an ARM machine. 

# Redis Example
This example is based on Redis server. You can find everything you need in [here](https://github.com/systems-nuts/hcontainer-tutorial/tree/master/live-migration) including a script to help you with the migration.

## Prepare Redis
```
https://github.com/systems-nuts/hcontainer-tutorial.git

# Move all the related file to the /tmp
cd hcontainer-tutorial/live-migration
cp -r live-redis/tmp
cp redis-cli /tmp
cp redis-benchmark /tmp

# Start Redis in another shell or background as daemon
cd /tmp/live-redis; ./redis-server --daemonize yes 

# Randomly insert key-values into Redis server, create fake database
# By default it will use localhost and port 6379
/tmp/redis-benchmark -t set -n 1000000 -r 10000000 

# Use redis-cli to disable the Redis consistency and insert a special key-value {POPCORN:NRPCPOP}
/tmp/redis-cli config set save ""  
/tmp/redis-cli set POPCORN NRPCPOP 
```

### Pre-dump
We only pre-dump once, if you want to try more, following these materials: [Iterative migration](https://criu.org/Iterative_migration) and [Issue#1004](https://github.com/checkpoint-restore/criu/issues/1004#issuecomment-605421792)
```
cd /tmp 
# The dir store the pre-dumped imgaes
mkdir predump 

# Get the process ID of the running redis-server
PID=$(ps -A | grep redis-server | awk '{print $1}' | sed -n '1p') 

sudo criu-het pre-dump --arch aarch64  -t $PID --images-dir predump  --track-mem --shell-job --tcp-established

# Copy all pre-dumped images and application binaries to the target machine
scp -r live-redis $TARGET_MACHINE:/tmp  
scp -r predump $TARGET_MACHINE:/tmp 
```
### Final-dump
```
# Final dump, reference the previous dump
sudo criu-het dump --arch aarch64 -j -t $PID --images-dir realdump/  --track-mem --shell-job --tcp-established --prev-images-dir ../predump 

# remove the soft link, it may broken after transfering to another machine
sudo rm -r /tmp/realdump/parent

# Send the final dumped images
sudo scp -r /tmp/realdump $TARGET_MACHINE:/tmp  

ssh $TARGET_MACHINE "cp /tmp/live-redis/redis-server_aarch64 /tmp/live-redis/redis-server"

# Re-create the soft-link in target machine
ssh $TARGET_MACHINE "cd /tmp/realdump/ ; ln -s ../predump/ parent"
```

## Restore
```
ssh $TARGET_MACHINE "cd /tmp; sudo criu-het restore -j --tcp-established --images-dir realdump/ "

# You can check the migration by call redis-cli 
/tmp/redis-cli -h $TARGET_MACHINE -p 6379 get POPCORN 
>> NROCPOP 
```
### Use script
```
# The script is only for test the live migration.
./live_migration.sh $TARGET_MACHINE
```
 