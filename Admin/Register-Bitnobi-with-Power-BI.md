Before Bitnobi can export data to Power BI, your deployment of Bitnobi needs to be registered with Microsoft and some credentials need to be generated. Please note that a Microsoft account with Global Admin privilege is needed to set API permissions. The steps are described below:

### 1. Login to the Power BI Developer Web site
Direct your browser to `https://dev.powerbi.com/apps/` and log in as a global admin for your organization
* you will be sent to a section labelled **Step 1:**. Select `Sign in with your existing account` then press `Next`.
* section **Step 2:** will now open up. fill: 
  * an `Application Name`. e.g. `Bitnobi test`
  * select the `Application Type` as "Server-side web application"
  * for `Home Page URL` enter some valid URL (e.g. https://bitnobi.com/). Currently this field is not used.
  * for `Redirect URL` enter some valid URL (e.g. https://bitnobi.com/). Currently this field is not used.
  * for `API access` press the "Select all" button.
  * finally press the `Register` button.
* when registration is complete, you will be presented with an `Application ID` and `Application secret`. You will need these values for entering into Bitnobi, so make a temporary copy somewhere.


### 2. Grant Access in Azure AD
Direct your browser to `https://portal.azure.com` and login as same user as in step 1.
* click on the icon for `Azure Active Directory`
* in the left sidebar, click on `App registrations`. You should see the Bitnobi App that you registered in step 1. Click on your registered Application.
* click on API permissions in left sidebar
* click on button `Grant admin consent for Bitnobi Inc.`, then press `Yes`

### 3. Enter Power BI Credentials into Bitnobi
Direct your browser into your Bitnobi page, and sign in as administrator
* navigate to the `Admin` section in the left navbar and select `Application Registrations`. This 
* click the `New` button and you will be presented with a `Edit Application Registrations` dialog. Enter the following:
  * `Name` and `Description`,
  * select `Appliction Type` as ` Powerbi`,
  * enter the `Client Id` created during Power BI registration (e.g. bca46937-a3ad-4e4c-8b12-53666d7f125f)
  * enter `Client Secret` created during Power BI registration (e.g. GlMY2fPcSlOkUtD4WKizoBqu8xrhpVTjtN1bilghNlA=)
* press the `Submit` button.


