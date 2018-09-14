# CONTENTS
+ [Prerequisite](#prerequisite)  
+ [Install Extensions](#install-extensions)


# PREREQUISITE
+ [Install Visual Studio Code (VS Code)](https://code.visualstudio.com/download).
+ Obtain MSaaS API credentials (Tenant ID, App/Client ID, Support Area Path, Entitlement ID, etc) from Microsoft.
+ Prepare a self-signed SSL [certificate](https://blogs.msdn.microsoft.com/kaushal/2010/11/04/various-ssltls-certificate-file-typesextensions/) (in DEV and UAT). Keep private key (preferrably *.pem) and register public key with Microsoft. This may be created in [various ways](https://www.google.com/search?q=how+to+create+self-signed+certificate&oq=how+to+create+self-signed+certificate&aqs=chrome..69i57.10550j0j1&sourceid=chrome&ie=UTF-8), depending on the system and resources at hand.


# INSTALL [EXTENSIONS](https://code.visualstudio.com/docs/editor/extension-gallery)
1. Open VS Code, click *Extensions* side bar to install the necessary extensions.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/001.png)

2. In the Extensions Market Place search bar, search for *Java Extension Pack*.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/002.png)

3. Click Green **Install** icon to install.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/003.png)

4. Multiple dependencies ([*Debugger for Java*](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-debug), [*Java Extension Pack*](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack), [*Java Test Runner*](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-test), [*Language Support for Java*](https://marketplace.visualstudio.com/items?itemName=redhat.java), and [*Maven for Java*](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-maven)) are automatically installed together.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/004.png)

5. After completion, click one of the **Reload** icons to activate the extension.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/005.png)

6. Verify all five extensions have been installed without error.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/006.png)
