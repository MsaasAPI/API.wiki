# PREREQUISITE
+ [Get started with Postman to Access MSaaS API](https://github.com/MsaasAPI/API/wiki/Get-started-with-Postman-to-Access-MSaaS-API).
+ *(optional)* Gain some familiarity with [Postman debugging tools](https://www.getpostman.com/docs/v6/postman/collection_runs/debugging_a_collection_run)..


# RUN GET CASE REQUEST
1. Launch Postman. If Postman sidebar does not already appear, click *Hide Sidebar* button at bottom left corner to toggle sidebar.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/009.png)

2. Click **Collections** tab.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/010.png)

3. Click **Msaas API** folder to show the content.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/011.png)

4. Click **Partner Scenarios** folder under Msaas API collection.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/029.PNG)

5. Multiple requests can be found with numbering and naming very similar with those in Field Mapping spreadsheet provided by Microsoft.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/030.png)

6. Click **GET 200 v1 Get Case** request, and click **Pre-request Script** tab.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/031.png)

7. Notice that there is one-liner method call to *eval()*.  
```eval(pm.globals.get("validateAndUpdateToken"))(false);```

   This call first compiles and executes the serialized function *validateAndUpdateToken()*, which is stored as Global variable under the name *validateAndUpdateToken*. This Global variable is first assigned during the execution of *GET 000 Environment Initialization* request (see [Get started with Postman to Access MSaaS API](https://github.com/MsaasAPI/API/wiki/Get-started-with-Postman-to-Access-MSaaS-API#script-execution) for details).

8. and click **Tests** tab. The script under **Tests** tab parses returned case JSON and stores the extracted attributes (such as *ParnterCaseReferenceIdGuid*, *DefaultCustomerIdGuid*, *NewestContactIdGuid*, etc) as Environment variables for later use.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/031.png)

7. Click any POST or PATCH request (say, 100 Create a case), and click Body tab. POST requests to MSaaS API generally have a JSON payload as the request body. For example, a case JSON for creating a case, and note JSON for creating a note, etc. Note that the expected response for a PATCH request is HTTP 204, which contains no content, while that for a POST request is HTTP 201, which contains an unique ID (Case Number, GUID, etc) of the entry created.