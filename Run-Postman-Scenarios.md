# PREREQUISITE
+ [Get started with Postman to Access MSaaS API](https://github.com/MsaasAPI/API/wiki/Get-started-with-Postman-to-Access-MSaaS-API).
+ *(optional)* Gain some familiarity with [Postman debugging tools](https://www.getpostman.com/docs/v6/postman/collection_runs/debugging_a_collection_run).


# CREATE [ENVIRONMENT](https://www.getpostman.com/docs/v6/postman/environments_and_globals/manage_environments)
1. Launch Postman. If Postman sidebar does not already appear, click *Hide Sidebar* button at bottom left corner to toggle sidebar.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/009.png)

2. Click **Collections** tab.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/010.png)

3. Click **Msaas API** folder to show the content.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/011.png)

4. Click **Partner Scenarios** folder under Msaas API collection.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/029.PNG)

5. Multiple requests can be found with numbering and naming very similar with those in Field Mapping spreadsheet provided by Microsoft.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/030.PNG)

6. Click on GET Case request, and click Tests tab. The script under Tests tab parses returned case JSON and stores the extracted attributes (such as ParnterCaseReferenceIdGuid, DefaultCustomerIdGuid, NewestContactIdGuid, etc) as Environment variables for later use.