As an alternative to using the built-in user/password authentication,
Bitnobi can be configured to have users sign-in with Google.

To set this up, the administrator first needs to create a Google project and register the Bitnobi callback ID. Then in Bitnobi, use the `Admin > External Authentication` page to enable Google authentication and register the Client ID and secret.



### Creating a Bitnobi Client in Google

The Bitnobi administrator first needs to log into Google (create a Google account if you don't have one). Only this Google ID is able to change the Google re

As a Google user, navigate to ` https://developers.google.com/identity/sign-in/web/sign-in '
then click on the button `Configure a project`

Either "Create a new project" or use an existing one, then press the`Next` button.

Enter the "Product name". For example "Bitnobi", then press the`Next` button.

For "Configure your OAuth client" select "Web server" then enter
the URL:

https://bitnobi.mydomainname.com:3000/auth/callback/google

then press the `Create` button.
This will create ClientID and Client Secret values similar to:

```
Client ID:
703646876250-eeof37n05htb3s1n92o8hmv42an0i37g.apps.googleusercontent.com

Client Secret:
cKU9SE05ODVkzbFLCEx0zM4Z
```
Leave this browser tab open for now.. you will need to copy the ClientID and Client Secret values into Bitnobi.

### Configure Bitnobi for signin with Google





### Subsequently changing or fetching Google information

If you should need to change the callback link at some later time, or look up your client ID and Client secret, direct your browser to the link:
https://console.developers.google.com/

Select the Google Project that you used previously, then in the left hand navigation bar select "Credentials" subject.

In the OAuth 2.0 Client IDS area, click on your `OAuth client`

The "Client ID for Web application" page then displays Client ID, Client secret, Authorized redirect URIs. You can then change the 










