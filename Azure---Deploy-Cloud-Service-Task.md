# Azure - Deploy Cloud Service Task

## Description

The Deploy Cloud Service Task allows you to deploy, and create if necessary, an Azure Cloud Service.  In order to run this task, you will need an Azure account ([example here](http://mooneyblog.mmdbsolutions.com/index.php/2013/01/20/windows-azure-2-setting-up-an-account/)), a Cloud Service project ([example here](http://mooneyblog.mmdbsolutions.com/index.php/2013/01/18/windows-azure-1-building-a-simple-app/)), and a management certificate for that account ([example here, under Authentication](http://mooneyblog.mmdbsolutions.com/index.php/2014/04/17/windows-azure-5-deploying-via-c-using-mmdb-azure-management/))

## Syntax
    sriracha.run.exe --taskBinary=Sriracha.DeployTask.Azure.dll --taskName=DeployCloudServiceTask --configFile=.\MyDeployCloudService.json 

You can pull the deployment runner and task assembly into our solution with this NuGet package: http://www.nuget.org/packages/Sriracha.DeployTask.Azure/

## Configuration File Format
| Field Name | Parent | Description |
|-----|-----|-----|
| AzureSubscriptionIdentifier | Root | Identifies Azure Subscription.  [See here for how to get this value](http://mooneyblog.mmdbsolutions.com/index.php/2014/04/17/windows-azure-5-deploying-via-c-using-mmdb-azure-management/#Authentication) |