### Example for popcorn-hello migration from ARM to x86

Pull the Popcorn helloworld image from Docker hub
```bash
docker pull 123toorc/hcontainer-helloworld:hcontainer
```

Run docker image, the Docker Container ID will return on standard output, ARM need add capabilities
```bash	
docker run --cap-add all -d 083c6d4dfcb3  

->	a40a7eb069172dc64dc771128cce91e942656f1cfe8b4d11ac97a99b08f64fd9
```
**(SKIP)If migration is from x86 to ARM, either run with "cap-add all" and stop container then restore the container, or create a container and change the capabilities in hostconfig.json file**
```bash	
vim hostconfig.json
#Change the Capability option to add all capabilities. Otherwise, popcorn(latest version compiler) aarch64 binary will not run inside docker.

#Replace "CapAdd":null with "CapAdd":["all"] in hostconfig.json

#Restart docker to store/use configration changes

service docker restart
```

(SKIP)Start the container (if using docker run --cap-add all -d %IMAGE_ID, please ignore this step, because the Container is running as detached):
```bash	
docker container start <Docker Container ID>
```

Notify the process, docker-popcorn-notify takes 2 arguments, the Container ID(long or short), target archtecture.

```bash
cd hcontainer-tutorial
./docker-popcorn-notify a40a7eb069172d x86-64
```

After notify succeeded, use docker checkpoint create to create a checkpoint, name is last arg (we name it as simple in this example)

```bash	
docker checkpoint create a40a7eb069172d simple
```
Call recode script to recode the image file, it will copy the image file to current directory. 
**recode.sh take 3 args, 1.Container Id (long or short)  2.Checkpoint name  3.Target archtecture**

```bash	
cd scripts/
./recode.sh a40a7eb069172d simple x86-64
```

**recode.sh will take take the checkpoint, and the output directory will be generated in /tmp**
Send recode checkpoint images to target machine
```bash	
scp -r /tmp/simple $target@x86_machine:~
```
Login to target machine 

```bash
ssh $target@x86_machine
```
In target machine still need a same container **Noticed: if migration is from x86->ARM, after create a Container, user must go to the container dir to change the hostconfig.json to add capabilites. Or instead of create a container, just do '$docker run --cap-add all -d 0beb2a3a9474' then stop the container before restore.**

```bash	
docker pull 123toorc/hcontainer-helloworld:hcontainer

docker run --cap-add all 0beb2a3a9474

 ->	7637bbed740829f374c7ff365b171f387206acccb1b604af3b87ab537bbc44d2

docker container stop 7637bbed740829f374c7ff365b171f387206acccb1b604af3b87ab537bbc44d2
```

Copy the checkpoint images to target machine container checkpoints directory
```bash
cp -r ~/simple /var/lib/docker/containers/7637bbed740829f374c7ff365b171f387206acccb1b604af3b87ab537bbc44d2/checkpoints
```
Container restart from checkpoint 
```bash
docker container start --checkpoint simple 7637bbed74082
```
If it shows running, which means migration successfully, also you can check popcorn-hello output in log file located in the container directory
```bash
docker ps
```