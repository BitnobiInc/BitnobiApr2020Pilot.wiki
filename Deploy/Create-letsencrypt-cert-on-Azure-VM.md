By default, Bitnobi is bundled with self-signed certificates to support HTTPS.
These will generate browser warnings the first time that a user connects to your Bitnobi site. 
For a proper configuration, the Bitnobi customer should obtain proper CA signed certificates to be install into the Bitnobi server.

The following instructions describe the steps to obtain a letsencrypt certificate for an Azure VM running linux. More details on letsencrypt can be found on their website "https://letsencrypt.org/" and their documentation site "https://letsencrypt.org/docs/". Instructions for the `certbot` software were derived from "https://certbot.eff.org/lets-encrypt/ubuntubionic-other" and "https://certbot.eff.org/docs/using.html".

### 1. Setting an FQDN for your Azure VM.
A fully qualified domain name is required to get a CA signed certificate.
If you have not already set up an FQDN for your Bitnobi VM, use the Azure portal to navigate to the VM. In the Overview section there is a field displaying `DNS name`. Click on this field and enter a unique server name. If Azure indicates that the name is taken, enter a different name. When done press `Save`. This will generate a public FQDN for your VM. Please save a copy of your FQDN, you will need it for a later step, and you will need it when using Chrome to access your Bitnobi (domain name in the URL must match the certificate).

### 2. Temporarily open up port 80
The certbot software temporarily starts up a website to prove to letencrypt that you have control of this FQDN. To do this, port 80 must be accessible on your VM.

Using the Azure portal, navigate to your VM's `Networking` settings. If port 80 is not in the list of "Inbound port rules", press the button `add an inbound port rule` and add port 80 to the `Destination port ranges` field.

### 3. Install Certbot into your VM
The `certbot` software (certbot.eff.org) is what generates and renews certificates for your VM. 

First you need to connect to your VM via SSH.

You'll need to add the Certbot PPA to your list of repositories. To do so, run the following commands:
```
sudo apt-get update
sudo apt-get install software-properties-common
sudo add-apt-repository universe
sudo add-apt-repository ppa:certbot/certbot
sudo apt-get update
```

Run this command to install Certbot.
```
sudo apt-get install certbot
```

Run this command to get a certificate. Certbot will temporarily spin up a webserver on your machine. It will prompt you to for an email address, request agreement of license, and the FQDN of your VM (e.g. test-bitnobi-1.centralus.cloudapp.azure.com).
```
sudo certbot certonly --standalone
```

All generated keys and issued certificates can be found in /etc/letsencrypt/live/$domain

### 4. Examine certificate contents
For example if your VM's FQDN is `test-bitnobi-1.centralus.cloudapp.azure.com` , you can check the certificate with the following command:
```
sudo openssl x509 -in /etc/letsencrypt/live/test-bitnobi-1.centralus.cloudapp.azure.com/fullchain.pem -noout -text
```
