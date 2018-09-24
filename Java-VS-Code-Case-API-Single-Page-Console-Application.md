# CONTENTS
+ [Prerequisite](#prerequisite)  
+ [Download Demo01](#download-demo01)


# PREREQUISITE
+ Complete [Get Started with VS Code for Java](https://github.com/MsaasAPI/API/wiki/Get-Started-with-VS-Code-for-Java).
+ Complete [Set up SSL Keystore for Java Case API Application](https://github.com/MsaasAPI/API/wiki/Set-up-SSL-Keystore-for-Java-Case-API-Application).


# DOWNLOAD DEMO01
1. There are multiple approaches to accomplish this:
    + Download entire repository: Navigate to [repository home page](https://github.com/MsaasAPI/API), and then click **Clone or download** button to download entire folder. This is NOT advisable due to its huge size (containing many images for wiki pages and projects in multiple programming languages). 
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/057.png)
    + Download specific folder (Demo01) via [SVN](https://stackoverflow.com/a/18194523).
    + Download specific folder (Demo01) via [browser extension/addon](https://stackoverflow.com/a/33753575). The demo may be found in [Download Certain Project from Git Repository](https://github.com/MsaasAPI/API/wiki/Download-Certain-Project-from-Git-Repository) wiki page.

2. Unzip/Extract the folder.

3. Open VS Code. Then open the project folder by either a. click Open Folder button, b. hotkey **Ctrl K** + **Ctrl O**, or c. **File** > **Open Folder…**.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/008.png)
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/009.png)

4. Select target folder (extracted zip file folder) on [*File Explorer*](https://en.wikipedia.org/wiki/File_Explorer), and click **Select Folder** button.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/010.png)

📑Earlier version might have **Integrated Terminal** instead of **Terminal** selection📑

5. Toggle open the *Integrated Terminal* by either a. click **View** > **Terminal** or b. hotkey **Ctrl `**.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/011.png)

6. The Integrated Terminal shall appear at the bottom right corner. Note that there are [several shells available](https://code.visualstudio.com/docs/editor/integrated-terminal#_configuration): *Windows Command Line*, *PowerShell*, *Bash*, and *Git Bash*, which may be specified in [User Settings](https://code.visualstudio.com/docs/getstarted/settings).
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/012.png)

7. Compile project by opening *Command Palette*, type the following command, and hit **Enter** key.
    ```
    Tasks: Run Build Task
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/026.png)

8. Then type the following command, and press **Enter** key.  
    ```
    Compile
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/027.png)

9. Then type the following command, and press **Enter** key.  
    ```
    Continue without scanning the task output
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/028.png)

10. On the pop-up *Integrated Terminal*, verify the build is successful.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/029.png)

11. Press **F5** key to launch the debugger. During the first-time launch, select **Java** for the following pop-up query.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/030.png)
