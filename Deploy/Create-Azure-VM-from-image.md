Once you have created a VM custom image, it takes only a single command to create a new VM from it.


Use your browser to log into to https://portal.azure.com and open the Azure Cloud Shell (>_ icon beside the Search bar in the top row). This will open a terminal window at the bottom of the browser window. 

The following command will create the VM. 
Please subsititute your values for the Resource group, VM name, image name, userid and password.
```
az vm create \
    --resource-group myResourceGroup \
    --name myVMfromImage \
    --image myImage \
    --admin-username azureuser \
    --admin-password myPassword
```
Creating this VM may take a couple of minutes. 
Note that in this example we are using username/password authentication via SSH which is only recommended for testing purposes.
For production use it is more secure to generate and use an RSA public key for login, and this is described in the Azure documentation.

### Connecting to the VM via SSH
In the Azure portal, navigate to "Home > Virtual machines > myVMfromImage" and go to the "Overview" section. 
There you will find the public IP address of the VM. 
You can if you wish also assign a DNS name to this VM, on the azure domain. Note that you may need to try a few server names until you find one that is not already taken. For example: test-bitnobi-1.centralus.cloudapp.azure.com. You can then use the FQDN to access your Bitnobi fronend once it is deployed and started.

Use SSH (e.g. with the `PuTTY` application on Windows, or `terminal` and `ssh` on Mac) to log into your new VM using the username and password that you specified. 

You may find that executing docker commands (e.g. `docker images`) gives a permission error. In this case you should run:
```
sudo groupadd docker
sudo usermod -aG docker $USER
```
then close the SSH session and log back in again.

You may also need to open up the Bitnobi network ports. 
In the Azure portal, go to the `Networking` section of the VM, press the `Add inbound port rule` and enter:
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
