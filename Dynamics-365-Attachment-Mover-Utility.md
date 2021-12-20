Dynamics 365 “Attachment Migrator” is a tool that helps migrates files from local folder to Dynamics 365 (CE) as notes attachment using user preferred approaches. As of now three approaches are supported by the application and this is extensible.

1. Azureblob Storage : Local files will be moved to Azure blob from where using Power Automate flow it will be moved to Dynamics
1. Staging Entity:Local files will be moved to a staging entity in CRM from where using Power Automate Flow it will be moved to Dynamics entity.
1. Sharepoint: Local files will be moved to a folder in Sharepoint from where using Power Automate workflow it will be moved to Dynamics.

### System Requirements
1.	The local folder should contain a single json file which has the metadata containing the entity logical names, unique identifier of all the records (technically called as GUID), file name, isannotation and filefield name.
1.	The documents will be uploaded based on the isannotation field:-
a. if the condition is “True”, the file will be uploaded to the CRM entity.
b. if the condition is “False”, the content of the documents will be stored in the filefield name i.e. specified in the metadata to the record an entity.
1.	The user should have an active storage account in their Azure subscription.
1.	Approaches