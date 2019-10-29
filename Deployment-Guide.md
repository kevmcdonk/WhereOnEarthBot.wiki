The WhereOnEarthBot is mostly set up using an [ARM template](https://docs.microsoft.com/en-us/azure/azure-resource-manager/) to create the assets but before that you need to set up a few IDs. The steps are:

* Create an App Registration
* Create a Bing Maps API Key
* Create a Google Places API Key
* Create a Resource Group
* Deploy the template

For details on what is created, take a look at the [Architecture page](https://github.com/kevmcdonk/WhereOnEarthBot/wiki/Architecture).

## Create an App Registration

The first step is to create App Registration in Azure Active Directory and then record the App ID and Secret, making sure that you select "Accounts in any organizational directory (Any Azure AD directory - Multitenant) and personal Microsoft accounts (e.g. Skype, Xbox)" for the Supported Account Types:

![App Registration](https://www.mcd79.com/assets/images/2019/10/AppRegistrationForWhereOnEarthBot.gif)

## Create a Bing Maps API Key
To get a Bing Maps Key, follow the instructions [here](https://docs.microsoft.com/en-us/bingmaps/getting-started/bing-maps-dev-center-help/getting-a-bing-maps-key) and then keep hold of the key for a later step.

## Create a Google Places API Key
* Click on Get Started at https://developers.google.com/places/web-service/intro (you will need to sign in with a Google account)
* Select the Places API

![Create the Google Places API Key](http://www.mcd79.com/assets/images/2019/07/installing%20the%20bot%204.png)

* Add a project name and agree to the terms of service
* Sign up to a free account - you will have to enter a debit or credit card but no charges will be made unless account upgraded to full account
* Keep the API key for later steps.

## Create a Resource Group

In Azure, create an empty Resource Group to use.

![Create resource group](https://www.mcd79.com/assets/images/2019/10/ResourceGroupCreationForWhereOnEarthBot.gif)

## Deploy the template

You can deploy the template using ARM in Visual Studio or with the button below:

[![Deploy to Azure](https://azuredeploy.net/deploybutton.png)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fkevmcdonk%2FWhereOnEarthBot%2Fmaster%2FDailyBingChallengeBotDeployment%2Fazuredeploy.json)

Note that you may have to redeploy after the first one due to the App Service needing to exist for the Key Vault permissions to be set. Currently it can try and create the permissions before the App Service but works after a redeploy.