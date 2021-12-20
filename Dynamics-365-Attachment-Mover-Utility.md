Dynamics 365 “Attachment Migrator” is a tool that helps migrates files from local folder to Dynamics 365 (CE) as notes attachment using user preferred approaches. As of now three approaches are supported by the application and this is extensible.

1. Azureblob Storage : Local files will be moved to Azure blob from where using Power Automate flow it will be moved to Dynamics
1. Staging Entity:Local files will be moved to a staging entity in CRM from where using Power Automate Flow it will be moved to Dynamics entity.
1. Sharepoint: Local files will be moved to a folder in Sharepoint from where using Power Automate workflow it will be moved to Dynamics.

### System Requirements
1.	.NET Framework 4.7.2
1.	An active Azure Subscription 
1.      An active Dynamics 365 subscription
1.      An active sharepoint subscription
1.      A relatively faster internet connection to transmit files