# CONTENTS
+ [Prerequisite](#prerequisite)  

# PREREQUISITE
+ [Install Postman](https://www.getpostman.com/apps).
+ Obtain MSaaS API credentials (Tenant ID, App/Client ID, Support Area Path, Entitlement ID, etc) from Microsoft.
+ Prepare a self-signed SSL [certificate](https://blogs.msdn.microsoft.com/kaushal/2010/11/04/various-ssltls-certificate-file-typesextensions/) (in DEV and UAT). Keep private key (preferrably *.pem) and register public key with Microsoft. This may be created in [various ways](https://www.google.com/search?q=how+to+create+self-signed+certificate&oq=how+to+create+self-signed+certificate&aqs=chrome..69i57.10550j0j1&sourceid=chrome&ie=UTF-8), depending on the system and resources at hand.
+ *(optional)* Gain some familiarity with [Postman debugging tools](https://www.getpostman.com/docs/v6/postman/collection_runs/debugging_a_collection_run).


# CREATE [ENVIRONMENT](https://www.getpostman.com/docs/v6/postman/environments_and_globals/manage_environments)
1. Open Postman, click drop-down triangle at top left corner.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/001.png)

