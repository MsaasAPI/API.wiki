# CONTENTS
+ [Prerequisite](#prerequisite)  
+ [Create Keystore](#create-keystore)


# PREREQUISITE
+ Locate the private key file (*.pfx) and its password on your local box. This private key should be created by your team, or even created by you as self-signed certificate on your local box.
+ [Install Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html).


# CREATE KEYSTORE
1. Open the Command Prompt as administrator.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/036.png)

2. Navigate to JRE bin folder. JRE folder shall be located inside Java folder along with JDK folder.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/037.png)

3. Create a *keystore* with the following command
    ```
    keytool -genkeypair -alias mydomain -keyalg RSA -keystore myFavKeyStoreName.jks
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/038.png)


