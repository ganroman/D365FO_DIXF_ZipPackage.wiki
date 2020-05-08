This sample Azure Function can be integrated into Logic App to create data packages. 
![Inbound Flow](https://github.com/ganroman/D365FO_DIXF_ZipPackage/blob/master/InboundFlow.PNG)
* Create a folder in the Azure BLOB storage, associated with Azure Function
* Copy your file into this folder
* Copy manifest file and package header into this folder
* Call Azure Function providing the container name and the path to folder to be archived