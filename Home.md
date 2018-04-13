# Azure-AD-Automation

## Azure Active Directory automation PowerShell scripts.

### This repository contains automation PowerShell scripts for common Azure AD app / group management scenarios such as:

1. Creating Azure AD groups and defining roles and mapping them with Azure AD app roles.
2. Creating Azure AD Application to manage Azure SQL Server DB by adding the same as admin in the database & also adds members of an existing group in the AD as SQL server administrators.
3. Creating an Azure AD application with roles defined in it and also demonstrate setting up trust between 2 AD applications using delegated OAauth permission via Graph API.

_Each folder has necessary automation scripts and supporting files to facilitate the mentioned functionality. Below is how to run the scripts for the same: _

## 1. Creating AD Groups and mapping app roles

The _AzureADGroupsfolder_ has 2 scripts:

### * createAzureADGroups.ps1

This script will upload certificates to a given key vault (provided the executing azure account / service principal context has enough permissions to perform certificate upload operation on the key vault).

The following are the script parameters:

* userName = name of the key vault
* password = local file path of the certificate to be uploaded
* subscriptionName = password of the certificate
* ADGroupName = password of the certificate
* ADGroupDescription = password of the certificate


On executing the script the certificate will be uploaded to the key vault as a secured string and stored as a secret. The resource ID of the key vault and the secret will be written on to the host.