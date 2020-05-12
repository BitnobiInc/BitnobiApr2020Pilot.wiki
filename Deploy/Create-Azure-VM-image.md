Once you have created one VM, we recommend that you create a custom image from it. This allows you to deploy a new VM with a single Azure command.

There are many ways to create Azure custom images. Here is an example of the steps using Azure CLI commands. It is based on the documentation in  https://docs.microsoft.com/en-us/azure/virtual-machines/linux/capture-image. Please subsititute your values for the Resource group, VM name, image name etc.

### Deprovision the VM

Connect to your Linux VM with SSH and execute:
```
sudo waagent -deprovision+user
```
then type exit to close the SSH client.


### Create VM image

Use your browser to log into to https://portal.azure.com and open the Azure Cloud Shell (>_ icon beside the Search bar in the top row). This will open a terminal window at the bottom of the browser window. Enter the following commands:


Deallocate and mark the VM as generalized
```
az vm deallocate --resource-group myResourceGroup --name myVM
```
set the state of the VM as generalized 
```
az vm generalize --resource-group myResourceGroup --name myVM
```
Create the image
```
az image create \
    --resource-group myResourceGroup \
    --name myImage \
    --source myVM
```
Image management - List all images by name in a table format.
```
az image list \
    --resource-group myResourceGroup
```

