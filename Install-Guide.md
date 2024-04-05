# Download Solutions

Download the SPFx package file and Power Automate solutions from the [latest release](https://github.com/spsprinkles/entra-site-permission-manager/releases).

[![Releases](./images/releases.png)](./images/releases.png)

## Install SPFx Package

Add the SPFx package to you site collection or tenant app catalog. Deploy the SPFx package and make it available to all immediately.

_Note - If you choose not to make it available, then you must add the app manually to the site._
_[Reference from Microsoft](https://learn.microsoft.com/en-us/sharepoint/dev/spfx/tenant-scoped-deployment)_

## Create Page

Create a site page and add the solution to it.

[![Add To Page](./images/add_to_page.png)](./images/add_to_page.png)

When adding the solution for the first time, it will ask you to install the required list. Click on the install button.

[![Create List](./images/install.png)](./images/install.png)

After installation, the security dialog will be displayed. Review the access for the owners/members/visitors groups and click on **Configure** to apply them. Once the page refreshes, click the **Publish** button to make it available to others.

[![Security Configuration](./images/security_config.png)](./images/security_config.png)

# App Registration

## Create App Registration

Access Entra to add a new application registration.

[![App Registration](./images/app_registration.png)](./images/app_registration.png)

Select the option to add a new application.

[![New App Registration](./images/new_app.png)](./images/new_app.png)

Fill out the form.

[![New App Form](./images/new_app_form.png)](./images/new_app_form.png)

## Apply API Permission

Next, click on the **API permissions** from the sub-menu and then **Add a permission**.

_Note the Application (client) ID and Directory (tenant) ID for the flow configuration we will edit later on in the installation._

[![App Information](./images/app_information.png)](./images/app_information.png)

Select **Microsoft Graph** and then **Application permissions**.

[![Add Permission](./images/add_permission.png)](./images/add_permission.png)

From the search textbox, type in **Sites** and select the **Sites.FullControl.All** permission.

_The **Sites.Manage.All** and below will not work. This will require **FullControl** to apply the site permission._

[![Select API](./images/select_api.png)](./images/select_api.png)

You **must** grant consent for the permission to be applied.

[![Grant Consent](./images/grant_consent.png)](./images/grant_consent.png)

## Create Client Secret

Click on **Certificates & secrets** and add a new client secret. Note the value for later.

[![Client Secret](./images/client_secret.png)](./images/client_secret.png)

# Import Power Automate

Download the Power Automate package file from the [latest release](https://github.com/spsprinkles/entra-site-permission-manager/releases).

Access the power automate dashboard and import the solution.

[![Import Flow](./images/import_flow.png)](./images/import_flow.png)

When importing the solution you will be required to select **New** to create a new instance of the flow. Select the appropriate user or service account to use for the connection to SharePoint and Outlook.

[![Import Package](./images/import_package.png)](./images/import_package.png)

Once it imports, edit the flow and update the variables at the top to match your environment. The variables to update are:

* tenant id
* client id
* client secret

The tenant id and client id/secret values will come from the app registration we did previously. Save and publish the flow.

[![Update Variables](./images/update_variables.png)](./images/update_variables.png)

## Set Flow ID

From Power Automate, note the flow id from the url.

[![Flow ID](./images/flow_id.png)](./images/flow_id.png)

Go back to SharePoint and edit the SPFx webpart. We will need to set the **Flow ID** property now that it has been created.

[![SPFx Properties](./images/spfx_props.png)](./images/spfx_props.png)