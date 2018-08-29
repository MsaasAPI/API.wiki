# PREREQUISITES
+ [Install Postman](https://www.getpostman.com/apps).
+ Obtain MSaaS API credentials (Tenant ID, App/Client ID, Support Area Path, Entitlement ID, etc) from Microsoft.
+ Prepare a self-signed SSL [certificate](https://blogs.msdn.microsoft.com/kaushal/2010/11/04/various-ssltls-certificate-file-typesextensions/) (in DEV and UAT). Keep private key (preferrably *.pem) and register public key with Microsoft. This may be created in [various ways](https://www.google.com/search?q=how+to+create+self-signed+certificate&oq=how+to+create+self-signed+certificate&aqs=chrome..69i57.10550j0j1&sourceid=chrome&ie=UTF-8), depending on the system and resources at hand.

# INITIALIZATION
1. Open Postman, click drop-down triangle at top left corner.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/001.png)
2. Select "Environment" option to create a new [environment](https://www.getpostman.com/docs/v6/postman/environments_and_globals/manage_environments), which is a placeholder for key-value pairs.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/002.png)
3. Name the new environment (say, “Msaas Api Dev”). Click Add button.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/003.png)
4. Click "X" to dismiss the dialog (or simply press “Esc” key).
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/004.png)
5. Click [Import](https://www.getpostman.com/docs/v6/postman/collections/sharing_collections) button at top left corner to import [collection](https://www.getpostman.com/collection) compiled by Microsoft.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/005.png)
6. Click "Import From Link" tab.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/006.png)
7. Supply Collection Link provided by Microsoft, and click “Import”.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/007.png)
8. Alternatively, if Collection is available in JSON string, click "Paste Raw Text" tab, paste entire JSON string in the text box, and click “Import”.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/008.png)
9. After import, we are ready to work with collection. If Postman sidebar does not already appear, click “Hide Sidebar” button at bottom left corner to toggle sidebar.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/009.png)
10. Click “Collection” tab.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/010.png)
11. Click “Msaas API” folder to show the content.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/011.png)
