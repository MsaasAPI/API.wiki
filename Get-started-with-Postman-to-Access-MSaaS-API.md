# CONTENTS
+ [Prerequisite](#prerequisite)  
+ [Create Environment](#create-environment)
+ [Import Collection](#import-collection)
+ [Additional Preparations](#additional-preparations-optional)<sup>*optional*</sup>
+ [Script Execution](#script-execution)
+ [Script Execution Walk-through](#script-execution-walk-through-optional)<sup>*optional*</sup>

# PREREQUISITE
+ [Install Postman](https://www.getpostman.com/apps).
+ Obtain MSaaS API credentials (Tenant ID, App/Client ID, Support Area Path, Entitlement ID, etc) from Microsoft.
+ Prepare a self-signed SSL [certificate](https://blogs.msdn.microsoft.com/kaushal/2010/11/04/various-ssltls-certificate-file-typesextensions/) (in DEV and UAT). Keep private key (preferrably *.pem) and register public key with Microsoft. This may be created in [various ways](https://www.google.com/search?q=how+to+create+self-signed+certificate&oq=how+to+create+self-signed+certificate&aqs=chrome..69i57.10550j0j1&sourceid=chrome&ie=UTF-8), depending on the system and resources at hand.
+ Gain some familiarity with [Postman debugging tools] <sup>*optional*</sup>(https://www.getpostman.com/docs/v6/postman/collection_runs/debugging_a_collection_run).


# CREATE [ENVIRONMENT](https://www.getpostman.com/docs/v6/postman/environments_and_globals/manage_environments)
1. Open Postman, click drop-down triangle at top left corner.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/001.png)

2. Select **Environment** to create a new environment. Environment is functionally a placeholder for key-value pairs.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/002.png)

3. Name the new environment (say, *Msaas Api Dev*). Click Add button.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/003.png)

4. Click **X** symbol to dismiss the dialog (or simply press **Esc** key).
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/004.png)

5. Select *Msaas Api Dev* (or whichever name you made) from Environment dropdown list.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/029.png)


# IMPORT [COLLECTION](https://www.getpostman.com/collection)
1. Click **[Import](https://www.getpostman.com/docs/v6/postman/collections/sharing_collections)** button at top left corner to import the sample collection compiled by Microsoft.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/005.png)

2. Click **Import From Link** tab.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/006.png)

3. Supply Collection Link provided by Microsoft, and click **Import** button.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/007.png)

4. Alternatively, click **Paste Raw Text** tab, copy Collection script from [github repository](https://raw.githubusercontent.com/MsaasAPI/API/master/Postman/MsaasApiCollection.json), paste entire JSON string in the text box, and click **Import** button.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/008.png)

5. Or, download the collection using the button below:  
[![Run in Postman](https://run.pstmn.io/button.svg)](https://app.getpostman.com/run-collection/130c8fe7169632329329)

6. For other potential approaches, check [this](https://www.getpostman.com/docs/v6/postman/collections/data_formats) and [this](https://www.getpostman.com/docs/v6/postman/collections/sharing_collections).

7. After import, we are ready to work with collection. If Postman sidebar has not already appeared, click *Hide Sidebar* symbol at bottom left corner to toggle sidebar.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/009.png)

8. Click **Collections** tab.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/010.png)

9. Click **Msaas API** folder to show the content.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/011.png)

10. Click **GET 000 Environment Initialization** [Request](https://www.getpostman.com/docs/v6/postman/sending_api_requests/requests).
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/012.png)

11. Click **[Pre-request Script](https://www.getpostman.com/docs/v6/postman/scripts/pre_request_scripts)** tab.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/013.png)

12. Please have a look at the brief *README* section regarding the uses and fine prints of the scripts under this request. In a nutshell, the script in **Pre-request Script** tab is run for preparation before sending GET request to [JsRsaSign repository](http://kjur.github.io/jsrsasign/) for [JsRsaSign script](https://raw.githubusercontent.com/kjur/jsrsasign/master/jsrsasign-all-min.js), while the script in **[Tests](https://www.getpostman.com/docs/v6/postman/scripts/test_scripts)** tab is run afterwards for post-request processing and token request.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/014.png)

13. Further scroll down and find the following fields *ThumbPrint*, *ClientId*, *TenantId*, *PrivateKey*, and *SupportAreaPath* (SAP). The placeholders shown in red boxes below require user input.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/015.png)

    Attribute | Comment
    --------- | -------
    ThumbPrint | The public key certificate (*.[cer](https://support.ssl.com/Knowledgebase/Article/View/19/0/der-vs-crt-vs-cer-vs-pem-certificates-and-how-to-convert-them)) thumbprint the partner provided to Microsoft
    ClientId | Client ID (aka App/Application ID) shall be provided by Microsoft
    TenantId | [Tenant](https://docs.microsoft.com/en-us/previous-versions/azure/azure-services/jj573650(v=azure.100)#what-is-an-azure-ad-tenant) refers to Azure Stack for our purpose, whose Tenant ID shall be provided by Microsoft
    PrivateKey | The private key string of the private key certificate (*.pem) which the user/partner securely keeps
    SupportAreaPath | The routing parameter used to direct request to Azure Stack team


# ADDITIONAL PREPARATIONS <sup>*optional*</sup>
1. Go to Menu bar > **View** > **Show Postman Console** to open [Postman Console](http://blog.getpostman.com/2016/08/26/the-postman-console/).
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/016.png)

2. Verify console is launched and ready.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/017.png)

3. If clicking the [eye symbol](https://www.getpostman.com/docs/v6/postman/environments_and_globals/variables#quick-look-for-variables) at top right corner, we can examine the existing [Global and Environment variables](https://www.getpostman.com/docs/v6/postman/environments_and_globals/variables).
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/018.png)

4. If Postman is newly installed, there is likely no variable on the list, as shown below. On the other hand, if there is any existing variable on the list, please note that they will be erased by this script execution.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/019.png)


# SCRIPT EXECUTION
:heavy_exclamation_mark::heavy_exclamation_mark:**Any existing variables will be erased if running the script as is.**:heavy_exclamation_mark::heavy_exclamation_mark:
1. If there is any existing variable(s), which should not be erased, please comment out the following two lines of code in **Pre-request Scripts** tab.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/020.png)
    ```
    pm.globals.clear();
    pm.environment.clear();
    ```

2. Click **Send** button to run the scripts.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/021.png)

3. After execution, verify response Status is *200 OK*.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/022.png)

4. Click the eye symbol at top right corner again to verify the Global and Environment variables are populated on the list.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/023.png)

5. Now, we are ready to [run some scenarios](https://github.com/MsaasAPI/API/wiki/Run-Postman-Scenarios) against MSaaS API. The rest of article below is optional but informational.


# SCRIPT EXECUTION WALK-THROUGH <sup>*optional*</sup>
1. Switch to Postman Console, and verify the existence of various transactions with [successful response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#Successful_responses) (200 for GET, 201 for POST, 204 for PATCH, etc).
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/024.png)

:heavy_exclamation_mark::heavy_exclamation_mark: **[eval()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/eval) is vulnerable to malicious scripts and [should be avoided if possible](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/eval#Do_not_ever_use_eval!).**:heavy_exclamation_mark::heavy_exclamation_mark:  
2. First request acquired JsRsaSign script, which was immediately compiled. *eval()* is used here as [last resort suggested by Postman team](http://blog.getpostman.com/2015/09/29/writing-a-behaviour-driven-api-testing-environment-within-postman/) due to [Postman Sandbox](https://www.getpostman.com/docs/v6/postman/scripts/postman_sandbox)’s limitation on introducing dependencies.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/025.png)

3. Equipped with JsRsaSign dependency, [JWT](https://tools.ietf.org/html/rfc7519) was synthesized in the form of *[header.claims.signature](https://tools.ietf.org/html/rfc7519#section-3.1)*, where:  

+ Header is a base64Url-encoded string (For details, see [RFC7519 JOSE Header](https://tools.ietf.org/html/rfc7519#section-5)):
    ```
    { 
        alg: "RS256", 
        typ: "JWT", 
        x5t: [thumbprint converted from hex to base64Url]
    }
    ```

+ Claims (aka *payload* of [JWS](https://tools.ietf.org/html/rfc7515)) are a base64Url-encoded string (For details, see [RFC7519 Registered Claim Names](https://tools.ietf.org/html/rfc7519#section-4.1)):
    ```
    { 
        aud: https://login.microsoftonline.com/ [tenantid] /oauth2/token
        nbf: [current 10-digit POSIX timestamp]
        exp: [near-future (say, 10 min from now) 10-digit POSIX timestamp]
        jti: [Random GUID]
        iss: [clientId]
        sub: [clientId]
    }
    ```
+ Signature is the digital signature computed by passing *header.claims* as input along with the private key through the RSA-SHA256 algorithm. This signing process was carried out by JsRsaSign static method [KJUR.jws.JWS.sign()](https://kjur.github.io/jsrsasign/api/symbols/KJUR.jws.JWS.html#.sign). For technical specification, see [RFC7515 A.2](https://tools.ietf.org/html/rfc7515#appendix-A.2).

4. Second request acquired the [access token](https://docs.microsoft.com/en-us/azure/active-directory/develop/v1-id-and-access-tokens) in the form of *[Bearer Token](https://tools.ietf.org/html/rfc6750)* by submitting the JWT as *[Client Assertion](https://tools.ietf.org/html/rfc7521)* along with [other payload parameters](https://docs.microsoft.com/en-us/azure/architecture/multitenant-identity/client-assertion) to Authorization Server *(login.microsoftonline.com/ [tenant id] /oauth2/token)*. Note that a. This is a POST request instead of GET, and b. The access token is also in the form of JWT *(header.claims.signature)*, but this time the Authorization Server is the issuer and signer.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/026.png)

5. Acquired access token (valid for one hour) was immediately persisted as Environment variable for later uses. Always take great care of the Bearer Tokens since whoever with this token has the same access as the intended user/partner to the MSaaS API. For details, see [this](https://docs.microsoft.com/en-us/azure/active-directory/develop/v1-id-and-access-tokens#types-of-tokens) and [this](https://tools.ietf.org/html/rfc6750#section-5).

6. The third request, with the access token, [created a new case](https://msegksdev.trafficmanager.net/swagger/ui/index?sapId=2e12ea69-0884-9b66-8431-13094bcbe81e#!/Cases/Cases_CreateCase) and obtained its case number.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/027.png)

7. The fourth request, with the access token and new case number, [retrieved the case JSON](https://msegksdev.trafficmanager.net/swagger/ui/index?sapId=2e12ea69-0884-9b66-8431-13094bcbe81e#!/Cases/Cases_GetCaseByCaseNumber) of the same.
![](https://github.com/MsaasAPI/API/blob/master/Postman/Images/028.png)

8. With that, we can now proceed to [Postman Scenarios](https://github.com/MsaasAPI/API/wiki/Run-Postman-Scenarios) section against MSaaS API.
