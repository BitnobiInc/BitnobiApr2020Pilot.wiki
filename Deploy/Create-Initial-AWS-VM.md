An AWS VM can be used to run Bitnobi.

AWS does offer a free tier for 12 months, but currently this is restricted to an EC2 instance (Linux t2.micro) that does not have enough RAM to run Bitnobi. At a very minimum 4 GB is required to run Bitnobi (t2.medium instance). Fortunately this is quite reasonably priced (around $1 USD/day).

Here is an example of the steps needed to create an AWS VM suitable for running the pilot version of Bitnobi. Please substitute your values for VM name, username etc.

### 1. Start:
* log into https://aws.amazon.com/console/ with your AWS account. In my case this took me to the US East (Ohio) Region.
* navigate to: `Services > Compute > EC2` and press the `Launch instance` button. 

### 2. Basics
in the **EC2** section:
* Select the Ubuntu Server 18.04 LTS / 64-bit (x86) VM
* Select the t2.medium instance (4 GiB RAM, 2 vCPU)
* press `Configure Instance Details` and enter:
```
Auto-assign Public IP - enable
```

### 3. Storage
Press the `Add Storage` button to go to the next step. default storage is 8 GiB, Free tier eligible for up to 30 GiB so enter 30 GiB for storage.

### 4. Add tags
Press the `Add tags` button to go to the next step. Nothing to add here.

### 5. Networking:
Press the `Configure Security Group` button. By default it enables SSH to access the VM.
Press the `Add rules` button to create rules for the following ports:
* port 3000 (Bitnobi Web UI)
* port 8888 (Jupyter notebooks)
* port 80 (HTTP port) for getting letencrypt certificate.
* port 443 (HTTPS port) for getting letencrypt certificate.

### 6. Launching VM
* Press the `Create new key pair` button and enter a name (e.g. bitnobi_aws_demo) for the key pair.
* Press the `Download (*.pem)` button to down load the file to your local laptop. This will be needed to establish an SSH session with your VM.
* Launch the VM.

### 7. Configuring PuTTY on your laptop
use PuTTYgen to transfrom *.pem file into a *.ppk file using the instructions at:
https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html

### 8. Connecting to your new VM

click "View Instances" in the AWS EC2 console to see status of VMs. Once your VM is deployed, make note of the public IP address and instance name. Something like:
```
public DNS: ec2-3-131-190-75.us-east-2.compute.amazonaws.com
public IP: 3.135.190.65
```
Here are instructions launch PuTTY on your Windows laptop and set up an entry for `bitnobi_aws_demo`:
* enter IP address into "Host Name" field, port 22
* select SSH for connection type, 
* Go to Category > Connection > Data, enter "ubuntu" for username
* Go to Category > Connection > SSH > Auth, click browser and select .ppk file for VM.
* Go to Category > Session and save settings.
* click `Open` to connect to your new AWS VM

Now you can continue with the Bitnobi deployment instructions in the [[Deploy Bitnobi]] page.


### 8. Log into the new VM
Use SSH (e.g. with the `putty` application on Windows, or `terminal` and `ssh` on Mac) to log into your new VM. Now you can continue with the Bitnobi deployment instructions in the [[Deploy Bitnobi]] page.

### 9. Deploy Docker
Bitnobi is distributed as docker images and so docker community edition must be installed on your VM. To test if docker is installed type the command `docker -v` and it should return something like:
```
Docker version 19.03.5, build 633a0ea838
```
If you need to install docker, Here is the condensed sequence of commands. Note that you need to type `y` after some of them. :
```
sudo apt update

sudo apt install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common
    
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
   
sudo apt update

sudo apt install docker-ce

sudo groupadd docker

sudo usermod -aG docker $USER
```

After executing the above commands, you need to logout and login again for the `usermod` change to take effect.
Note that if you create a custom image from this VM, you will need to run the `usermod` change again on any VM that you create with the image.

These were extracted from the following links:
* https://docs.docker.com/install/linux/docker-ce/ubuntu/ 
* https://docs.docker.com/install/linux/linux-postinstall/#manage-docker-as-a-non-root-user




