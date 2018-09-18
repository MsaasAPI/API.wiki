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

3. [Create a *keystore*](https://docs.oracle.com/javase/8/docs/technotes/tools/unix/keytool.html#keytool_option_genkeypair) with the following command.
    ```
    keytool -genkeypair -alias mydomain -keyalg RSA -keystore myFavKeyStoreName.jks
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/038.png)

4. Answer several questions (or left some blank). Type y or yes to confirm the information. If prompted for domain password, it may be left blank and simply press Return/Enter to proceed.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/039.png)

5. [Import private key certificate](https://docs.oracle.com/javase/7/docs/technotes/tools/solaris/keytool.html) with the following command.
    ```
    keytool -importkeystore -srckeystore "yourPath\yourPrivateKey.pfx" -srcstoretype pkcs12 -destkeystore myFavKeyStoreName.jks -deststoretype JKS
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/040.png)

