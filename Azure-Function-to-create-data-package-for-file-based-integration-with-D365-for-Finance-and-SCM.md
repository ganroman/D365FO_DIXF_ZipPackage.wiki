Dynamics 365 for Operation provides two primary sets of APIs, Recurring Integration APIs & Data Management Platform (DMF) package APIs, to support file based integration scenarios. These APIs allow DMF data files as well as data projects to be imported and exported from Dynamics 365 for Operations. Information about using Recurring Integration APIs are documented here

[https://docs.microsoft.com/en-us/dynamics365/operations/dev-itpro/data-entities/recurring-integrations](https://docs.microsoft.com/en-us/dynamics365/operations/dev-itpro/data-entities/recurring-integrations)

Showcase for the file based integration using Logic Apps can be found here
[https://github.com/Microsoft/Dynamics-AX-Integration/wiki/File-based-integration-using-Logic-Apps](https://github.com/Microsoft/Dynamics-AX-Integration/wiki/File-based-integration-using-Logic-Apps)

This sample Azure Function can be integrated into Logic App to create data packages. 
![Inbound Flow](https://github.com/ganroman/D365FO_DIXF_ZipPackage/blob/master/InboundFlow.PNG)
* Create a folder in the Azure BLOB storage, associated with Azure Function
* Copy your file into this folder
* Copy manifest file and package header into this folder


* Call Azure Function providing the container name and the path to folder to be archived

Azure Function creates a Zip data package inside the folder created before