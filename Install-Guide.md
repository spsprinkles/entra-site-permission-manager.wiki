# Installation Guide

## Download Solutions

Download the SPFx package file and Power Automate solutions from the [latest release](https://github.com/spsprinkles/entra-site-permission-manager/releases).

## Install SPFx Package

Add the SPFx package to you site collection or tenant app catalog. Deploy the SPFx package and make it available to all immediately. _Note - If you choose not to make it available, then you must add the app manually to the site._

### Create Page

Create a site page and add the solution to it. When adding the solution for the first time, it will ask you to install the required list. Click on the install button. After installation, the security dialog will be displayed. Review the access for the owners/members/visitors groups and click on "Configure" to apply them.

## Import Power Automate

Access the power automate dashboard and import the solution. When importing the solution you will be required to select "New" to create a new instance of the flow. Select the appropriate user or service account to use for the connection to SharePoint and Outlook.

### Set Flow ID

Go back to SharePoint and edit the SPFx webpart. We will need to set the "Flow ID" property now that it has been created.

### Create App Registration

This flow will require the Graph API _Sites.Manage.All_ permission. Create an app registration in Entra and note the client id/secret values.

### Edit Flow

You will need to edit the flow and set the tenant id, client id and client secret values.