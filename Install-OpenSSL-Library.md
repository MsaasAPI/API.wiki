1. OpenSSL library is an open source software, and may be installed from various source, such as the [official website](https://www.openssl.org/source/), [GitHub repository](https://github.com/openssl/openssl), or [OpenSSL Wiki - Binary Distribution](https://wiki.openssl.org/index.php/Binaries). In this page, [Shining Light Productions](http://slproweb.com/products/Win32OpenSSL.html) will be leveraged.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/040.png)

2. Download proper OpenSSL installer. In this document, *Win64 OpenSSL v1.1.1* installer will be downloaded.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/041.png)

3. Follow instructions, leave the default selections, and click multiple **Next** to complete the installation. 

4. <sup>*optional*</sup> After installation, run *Command Prompt* as administrator.  
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/036.png)

5. <sup>*optional*</sup> Chanage directory to OpenSSL bin folder.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/042.png)

6. <sup>*optional*</sup> Run the following command to enter the interactive mode with an [*OpenSSL>* prompt](https://wiki.openssl.org/index.php/Command_Line_Utilities#Getting_started_with_your_openssl_toolkit).
    ```
    openssl
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/043.png)

7. <sup>*optional*</sup> Run the following command to list all supported SSL/TLS ciphers.
    ```
    ciphers
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/044.png)

8. <sup>*optional*</sup> To exit *OpenSSL prompt*, run the following command.
    ```
    exit
    ```

9. <sup>*optional*</sup> The same command *ciphers* within *OpenSSL prompt* in 7. may be executed outside prompt by running the following command.
    ```
    openssl ciphers
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/045.png)

10. <sup>*optional*</sup> For other common commands and usages, see [Command Line Utilies](https://wiki.openssl.org/index.php/Command_Line_Utilities) wiki page.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/046.png)

