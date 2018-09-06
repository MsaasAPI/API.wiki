# PREREQUISITE
+ [Get started with Postman to Access MSaaS API](https://github.com/MsaasAPI/API/wiki/Get-started-with-Postman-to-Access-MSaaS-API).
+ *(optional)* Gain some familiarity with [Postman debugging tools](https://www.getpostman.com/docs/v6/postman/collection_runs/debugging_a_collection_run).


# Folder-level Pre-request Scripts Run
:heavy_exclamation_mark::heavy_exclamation_mark: **[eval()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/eval) is vulnerable to malicious scripts and [should be avoided if possible](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/eval#Do_not_ever_use_eval!).**:heavy_exclamation_mark::heavy_exclamation_mark:  
+ Upon clicking **Send** button to run any one of the requests under the folder **Partner Scenarios**, the following script will be run behind the scene before the main request is actually sent. Note that *false* is passed as argument indicating it is NOT forcing token update.
    ```
    eval(pm.globals.get("validateAndUpdateToken"))(false);
    ```
+ What this does is to 
    1. Extract the serialized *validateAndUpdateToken* script (pseudocode below) stored in the Global variable under the same name,
    ```
    if NOT forcing update, bearer token present, and token expiration is more than 10 seconds from now:
        return
    else
        compile JsRsaSign script (stored as Global variable under the name "020_JsRsaSign")
        draft jwt header and claims with auth end point, Client/APP ID, thumbprint, etc
        compute jwt signature with private key via JsRsaSign
        make request to Authorization Server endpoint for access token (Bearer Token)
        store access token for later use
    ```
    2. Evaluate (compile and execute) the said script,
    3. Make preliminary validation on the access token, and
    4. Request for new access token if needed.


# Folder-level Tests Run
:bookmark_tabs:The following scenario is NOT expected to occur often. More common scenarios shall be something like access token is expired or missing, which are well covered by [above scripts](https://github.com/MsaasAPI/API/wiki/Run-Postman---Partner-Scenarios#folder-level-pre-request-scripts-run):bookmark_tabs:
+ Upon receiving response from any one of the requests under the folder **Partner Scenarios**, the following script will be run behind the scene.
    ```
    if (pm.response.code == 401) {
        eval(pm.globals.get("validateAndUpdateToken"))(true); // Forcibly/Unconditionally (hence "true" as argument) request a new token regardless if one is present.
        console.log("Access Token is being updated. Please try again the originally intended request.");
        return;
    }
    ```
+ What this does is to do the following should any given response code is HTTP 401 (Not Authorized):
    1. Extract and evaluate the same serialized *validateAndUpdateToken* script, and request new access token without first validating the existing one (by passing *true* argument for *forcibly updating token),
    2. Console-log the token update to notify user to re-run the same request.
+ Notice that no [Postman Test Scripts](https://www.getpostman.com/docs/v6/postman/scripts/test_scripts) are found above. Although **Tests** tab is intended mainly for testing, it is NOT exclusively for testing. **Tests** tab is simply a placeholder for scripts to be run after return of main requests.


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