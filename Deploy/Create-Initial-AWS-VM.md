An Azure VM can be used to run Bitnobi.

The first time you will need to create a VM specifying a lot of details. Once you have one VM, we recommend that you create a custom image from it. This allows you to deploy a new VM with a single Azure command.

Here is an example of the steps needed to create an Azure VM suitable for running the pilot version of Bitnobi. Please subsititute your values for the Subscription, Resource group, VM name, username etc.

### 1. Start:
* log into https://portal.azure.com with your Azure account
* navigate to: `Home > Virtual machines` and press the `Add` button

### 2. Basics
in the **Basics** section enter the following:
```
Subscription: mySubscription
Resource group: myResourceGroup
VM name: myVM
Region: (US) Central US
Image: Ubuntu Server 18.04 LTS
Size: Standard B2ms (2 vcpu, 8 GB RAM)

Administrator account:
Authentication type: Password
Username: bitnobi
Password: <your password>
Confirm password: 

Inbound port rules:
SSH(22)  - to allow remotely connecting to the VM once it is started
```
Remember the Username and Password you specified above. These are the credentials you will need to log into the VM via SSH.

### 3. Disks
in the **Disks** section enter the following:
```
OS disk type: Premium SSD
```
Press the link `Create and attach a new disk` and enter the following:
```
Disk type: Standard HDD
Name: myVM_DataDisk_0
Size (GiB): 64
Source type: None (empty disk)
```

### 4. Networking:
in the **Networking** section enter the following:
```
Virtual network: myVM-vnet 
Subnet: default
Public IP: myVM-ip

NIC network security group: Basic
Public inbound ports: Allow selected ports
Select inbound ports: SSH
Accelereated networking: off
Load Balancing: No
```

### 5. Management:
In the `Management` section enter the following:
```
Enable basic plan for free: Yes

Monitoring: 
Boot diagnostics: On
OS guest diagnostics: Off
Diagnostics storage account: bitnobitestdiag

Identity: off
Auto-shutdown: off
Backup: off
```

### 6. Review and Create
* Review the parameters and press `Create`.
* deployment can take about 2 minutes.


### 7. Open more ports
Once the VM is created, go to the `Networking` section of the VM, press the `Add inbound port rule` and enter:
```
Destination port ranges: 3000
Protocol: TCP
Action: Allow
Name: Bitnobi
```
Press the `Save` button and then add another rule:
```
Destination port ranges: 8888
Protocol: TCP
Action: Allow
Name: Jupyter-notebooks
```
Note the `NIC Public IP` value. This is the IP address that you will use to SSH to the new VM. Alternatively you can assign a DNS name once the VM is created.

### 8. Log into the new VM
Use SSH (e.g. with the `putty` application on Windows, or `terminal` and `ssh` on Mac) to log into your new VM. Now you can continue with the Bitnobi deployment instructions in the [[Deploy Bitnobi]] page.

### 9. Mount Data Drive
Note that you need to mount the data drive that you allocated in the "Disks" section above. This can be done in the bash shell following the instructions in https://docs.microsoft.com/en-us/azure/virtual-machines/linux/attach-disk-portal#connect-to-the-linux-vm-to-mount-the-new-disk

You may want to restart the VM to verify that the automount of the /datadrive is working correctly.

You can use the `df -H` command to verify what disks are mounted.

### 10. Deploy Docker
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




