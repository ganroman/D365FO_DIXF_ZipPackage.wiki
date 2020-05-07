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

## References
Quartz.NET - Quartz.NET is a full-featured, open source job scheduling system that can be used from smallest apps to large scale enterprise systems and Recurring Integrations Scheduler is using it.

[Data Entities in Dynamics 365 for Finance and SCM](https://docs.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/data-entities/data-entities?toc=%2Fdynamics365%2Funified-operations%2Fdev-itpro%2Ftoc.json)

[File based integration using Logic Apps](https://github.com/Microsoft/Dynamics-AX-Integration/wiki/File-based-integration-using-Logic-Apps)

[Data management package API](https://docs.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/data-entities/data-management-api)