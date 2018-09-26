| [⏮API Prev](https://github.com/MsaasAPI/API/wiki/Get-Started-with-VS-Code-for-Java) | [API Next⏭](https://github.com/MsaasAPI/API/wiki/Java-VS-Code-Case-API-Sample-Application) |
| --- | --- |

# CONTENTS
+ [Prerequisite](#prerequisite)  
+ [Create Keystore](#create-keystore)
+ [Import Private Key](#import-private-key)
+ [Next Step](#next-step)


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


# [IMPORT PRIVATE KEY](https://stackoverflow.com/a/4714112)
1. [Import private key certificate](https://docs.oracle.com/javase/7/docs/technotes/tools/solaris/keytool.html) with the following command.
    ```
    keytool -importkeystore -srckeystore "yourPath\yourPrivateKey.pfx" -srcstoretype pkcs12 -destkeystore myFavKeyStoreName.jks -deststoretype JKS
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/048.png)

2. Supply both keystore *(Enter destination keystore password)* and private key *(Enter source keystore password)* passwords. Press **Enter** key and verify the result.
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/049.png)

3. Verify the Certificate info inside the keystore with the following command. Per [Oracle](https://docs.oracle.com/javase/10/tools/keytool.htm#JSWOR-GUID-5990A2E4-78E3-47B7-AE75-6D1826259549), use the *-list* command to print the contents of the keystore entry identified by -alias to stdout. If -alias alias is not specified, then the contents of the entire keystore are printed.
    ```
    keytool -list -keystore myFavKeyStoreName.jks
    ```

📑Record the certificate *alias* for later reference in the code📑  

4. After supplying Keystore password, at least 2 certificates will appear. Ignore *mydomain* certificate.
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/050.png)

5. *<sup>optional</sup>* Alternatively, we can run the same command with verbose option. Per [Oracle](https://docs.oracle.com/javase/10/tools/keytool.htm#JSWOR-GUID-5990A2E4-78E3-47B7-AE75-6D1826259549), the difference with/without *-v* is that, without verbose option, it prints the SHA-256 fingerprint of a certificate. With it, the certificate is printed in human-readable format, with additional information such as the owner, issuer, serial number, and any extensions.
    ```
    keytool -list -keystore myFavKeyStoreName.jks -v
    ```

📑Record the folder path to this keystore for later reference in the code📑

6. Unless specifically specified otherwise, the newly-created keystore will be located in Java JRE bin folder.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/051.png)

7. Now, you are ready to proceed to coding.


# NEXT STEP
1. Now you are ready to install and run the [sample application](https://github.com/MsaasAPI/API/wiki/Java-VS-Code-Case-API-Sample-Application).