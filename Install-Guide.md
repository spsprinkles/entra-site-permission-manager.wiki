# Installation Guide

<svg>
<foreignObject><div><style>
    img { display: block; margin-left: auto; margin-right: auto; width: 50%; }
</style></div></foreignObject>
</svg>

## Download Solutions

![Releases](./images/releases.png)

Download the SPFx package file and Power Automate solutions from the [latest release](https://github.com/spsprinkles/entra-site-permission-manager/releases).

## Install SPFx Package

Add the SPFx package to you site collection or tenant app catalog. Deploy the SPFx package and make it available to all immediately.

_Note - If you choose not to make it available, then you must add the app manually to the site._
_[Reference from Microsoft](https://learn.microsoft.com/en-us/sharepoint/dev/spfx/tenant-scoped-deployment)_

### Create Page

![Add To Page](./images/add_to_page.png)

Create a site page and add the solution to it.

![Create List](./images/install.png)

When adding the solution for the first time, it will ask you to install the required list. Click on the install button.

![Security Configuration](./images/security_config.png)

After installation, the security dialog will be displayed. Review the access for the owners/members/visitors groups and click on "Configure" to apply them. Once the page refreshes, click the "Publish" button to make it available to others.

## App Registration

![App Registration](./images/app_registration.png)

Access Entra to add a new application registration.

![New App Registration](./images/new_app.png)

Select the option to add a new application.

![New App Form](./images/new_app_form.png)

Fill out the form.

![App Information](./images/app_information.png)

Note the Application (client) ID and Directory (tenant) ID for the flow configuration we will edit later on in the installation. Next, click on the "API permissions" from the sub-menu and then "Add a permission".

![Add Permission](./images/add_permission.png)

Select "Microsoft Graph" and then "Application permissions".

![Select API](./images/select_api.png)

From the search textbox, type in "Sites" and select the "Sites.FullControl.All" permission. The "Sites.Manage.All" and below will not work. This will require "FullControl" to apply the site permission.

![Grant Consent](./images/grant_consent.png)

You **must** grant consent for the permission to be applied.

![Client Secret](./images/client_secret.png)

Click on "Certificates & secrets" and add a new client secret. Note the value for later.

## Import Power Automate

Download the Power Automate package file from the [latest release](https://github.com/spsprinkles/entra-site-permission-manager/releases).

![Import Flow](./images/import_flow.png)

Access the power automate dashboard and import the solution.

![Import Package](./images/import_package.png)

When importing the solution you will be required to select "New" to create a new instance of the flow. Select the appropriate user or service account to use for the connection to SharePoint and Outlook.

![Update Variables](./images/update_variables.png)

Once it imports, edit the flow and update the variables at the top to match your environment. The variables to update are:

* tenant id
* client id
* client secret

The tenant id and client id/secret values will come from the app registration we did previously. Save and publish the flow.

### Set Flow ID

![Flow ID](./images/flow_id.png)

From Power Automate, note the flow id from the url.

![SPFx Properties](./images/spfx_props.png)

Go back to SharePoint and edit the SPFx webpart. We will need to set the "Flow ID" property now that it has been created.