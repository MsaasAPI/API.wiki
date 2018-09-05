Due to the [limitation of Postman Sandbox](https://github.com/postmanlabs/postman-app-support/issues/882), the user's custom function in one request cannot be reused by later requests. The current workaround requires the use of Global/Environment variable as vessel 

The MSaaS API collection makes use of several 

The complete code snippet is at the bottom of this 


```eval(pm.globals.get("validateAndUpdateToken"))(false);```

   This call first compiles and executes the serialized function *validateAndUpdateToken()*, which is stored as Global variable under the name *validateAndUpdateToken*. This Global variable is first assigned during the execution of *GET 000 Environment Initialization* request (see [Get started with Postman to Access MSaaS API](https://github.com/MsaasAPI/API/wiki/Get-started-with-Postman-to-Access-MSaaS-API#script-execution) for details).




```
postman.setGlobalVariable("validateAndUpdateToken", (forceUpdate) => {
    let bearerToken = pm.environment.get("100s_200s_BearerToken");
    let now = new Date().getTime() / 1000 | 0;

    if(!forceUpdate){ // not forcing token update
        if(bearerToken){ // Bearer Token is present
            let jwtClaims = new Buffer(bearerToken.split(".")[1], "base64").toString('ascii'); // cell 0 contains header, cell 1 contains claims, and cell 2 contains signature 
            let jwtExpTimestamp = JSON.parse(jwtClaims).exp;
            if(jwtExpTimestamp - now > 10) // token expiration is more than 10 secs out from now
                return; // Skip token-update script below if not forcing token update, token is present, and not expired
        }
    }
    
    // Compile JsRsaSign script just retrieved from Github
    let navigator = {}; //fake a navigator object for the lib
    let window = {}; //fake a window object for the lib
    eval(pm.globals.get("020_JsRsaSign"));
    
    // Prepare JWT elements offline
    let privateKey = pm.environment.get("020_PrivateKey"); // Private Key from pem file
    let tenantId = pm.environment.get("020_TenantId");
    let clientId = pm.environment.get("020_ClientId");
    let authorizationUrl = "https://login.microsoftonline.com/" + tenantId + "/oauth2/token";
    let baseUrl = pm.environment.get("100s_200s_BaseUrl");
    let x5t = Buffer(pm.environment.get("020_ThumbPrint"), "hex").toString("base64").replace(/=/g, '').replace(/\+/g, '-').replace(/\//g, '_'); // Thumbprint in Base64URL format
    
    // Synthesize JWT offline
    let header = { 
        alg: "RS256", 
        typ: "JWT", 
        x5t: x5t
        };
    let payload = { 
        aud: authorizationUrl, // Authorization Server end point
        nbf: now, // Right now
        exp: now + 600, // 10 mins from now. Can be longer, but not advisible for security concern
        jti: require("uuid").v4(), // Random GUID
        iss: clientId, // App ID
        sub: clientId // App ID
        };
    let jwt = KJUR.jws.JWS.sign("RS256", header, payload, privateKey);

    // Prepare specs for requesting Bearer Token
    const tokenRequestSpecs = {
      url: authorizationUrl,
      method: "POST",
        header: "Content-Type:multipart/form-data",
        body: {
            mode: "formdata",
            formdata: [
                {key: "grant_type", value: pm.environment.get("020_GrantType")},
                {key: "resource", value: pm.environment.get("020_Resource")},
                {key: "client_assertion_type", value: pm.environment.get("020_ClientAssertionType")},
                {key: "client_assertion", value: jwt}
            ]
        }
    };
    
    // Makes POST: request Bearer Token
    pm.sendRequest(tokenRequestSpecs, function (err, res) {
        if(err){
            console.log(err);
        } else {
            // Store Bearer Token as global variable
            pm.environment.set("100s_200s_BearerToken", res.json().access_token);
        }
    });
});
```