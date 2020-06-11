## Prerequisites

1. Recommended Systems/AMIs: Linux 4.15.0-1043-aws #45-Ubuntu 18.04 LTS **x86_64** and **aarch64**  **Note: For Ubuntu 20.04 LTS user, the pre-requites packege of CRIU-HET is different, please following this** [Here](https://github.com/systems-nuts/criu-het/wiki/CRIUHET-Installation) 

2. Inorder to migrate in AWS machines, both of your machines need to have ssh-keygen setup. Since it is impossible to login to your AWS machine without public key. AWS will give you a public key, but in order to run the script successfully, higtly recomand user to set up ssh-keygen in your machines.
```bash
$ssh-keygen # keep default storage place, just keep click 'return' until done.  
#copy the content of ~/.ssh/id_rsa.pub to another machine ～/.ssh/authorizedi_keys
```

3. **The config.sh script will help you to do all following set-ups, with -i flag, it will compile and install criu.** The Script and more detail you can find in [here](https://github.com/systems-nuts/hcontainer-tutorial)
```bash
$ ./config.sh 
or
$ ./config.sh -i 
``` 

4. Install Docker (version 18.09). **Note: Docker version in both machine should be identical**
```bash
#x86
sudo add-apt-repository \
		    "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   		    $(lsb_release -cs) \
   		    stable"
#ARM
sudo add-apt-repository \
            	    "deb [arch=arm64] https://download.docker.com/linux/ubuntu \
   	   	    $(lsb_release -cs) \
   	            stable"
	    
	    
sudo apt-get update
sudo apt-get install docker-ce=5:18.09.6~3-0~ubuntu-bionic docker-ce-cli=5:18.09.6~3-0~ubuntu-bionic containerd.io -y
```

5. Verify Docker is installed correctly by running the hello-world image. (Offical instruction from Docker).
```bash
$ sudo docker run hello-world 
```

6. Turn on the Docker experimental feature and add the following (if daemon.json file does not exist, create it):
```bash
vim /etc/docker/daemon.json (docker daemon configration file)

{
	"experimental": true
}
```
7. Restart Docker
```bash
service docker restart
```