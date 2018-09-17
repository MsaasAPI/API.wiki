:bookmark_tabs:For those interested in [API](https://github.com/MsaasAPI/API) or [SB](https://github.com/MsaasAPI/SB) sample apps, only first 2 sections are mandatory:bookmark_tabs:
# CONTENTS
+ [Prerequisite](#prerequisite)  
+ [Install Extensions](#install-extensions)
+ [Create A Skeleton Project](#create-a-skeleton-project)
+ [Configure Skeleton Project](#configure-skeleton-project)


# PREREQUISITE
+ [Install Visual Studio Code (VS Code)](https://code.visualstudio.com/download).  
:bookmark_tabs:Java JDK and Maven installations are required regardless of the VS Code extensions:bookmark_tabs:  
+ [Install](http://www.oracle.com/technetwork/java/javase/downloads/index.html) and [configure](https://stackoverflow.com/a/6521412) Java JDK.
+ [Install](http://maven.apache.org/download.cgi) and [configure](http://www.mkyong.com/maven/how-to-install-maven-in-windows/) Maven.


# INSTALL [EXTENSIONS](https://code.visualstudio.com/docs/editor/extension-gallery)
1. Open VS Code, click *Extensions* icon on [activity bar](https://code.visualstudio.com/docs/getstarted/userinterface#_activity-bar) to install the necessary extensions.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/001.png)

2. In the Extensions Market Place search bar, search for *Java Extension Pack*.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/002.png)

3. Click either **Install** icon to install.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/003.png)

4. Multiple dependencies ([*Debugger for Java*](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-debug), [*Java Extension Pack*](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack), [*Java Test Runner*](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-test), [*Language Support for Java*](https://marketplace.visualstudio.com/items?itemName=redhat.java), and [*Maven for Java*](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-maven)) are automatically installed together.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/004.png)

5. After completion, click one of the **Reload** icons to activate the extension.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/005.png)

6. Verify all five extensions have been installed without error.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/006.png)

7. Now, you are ready to download and run [MSaaS Case API](https://github.com/MsaasAPI/API) or [Azure Service Bus listener](https://github.com/MsaasAPI/SB) sample applications. The rest of this wiki page may be skipped unless you would like to create a project from scratch.


# [CREATE A SKELETON PROJECT](https://stackoverflow.com/a/46727175)
1. Click [*Explorer*](https://code.visualstudio.com/docs/getstarted/userinterface#_explorer) icon on activity bar.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/007.png)

2. Open a folder by either a. click Open Folder button, b. hotkey **Ctrl K** + **Ctrl O**, or c. **File** > **Open Folder…**.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/008.png)
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/009.png)

3. Select target folder on [*File Explorer*](https://en.wikipedia.org/wiki/File_Explorer), and click **Select Folder** button.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/010.png)

:bookmark_tabs:Earlier version might have **Integrated Terminal** instead of **Terminal** selection:bookmark_tabs:

4. Toggle open the *Integrated Terminal* by either a. click **View** > **Terminal** or b. hotkey **Ctrl `**.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/011.png)

5. The Integrated Terminal shall appear at the bottom right corner. Note that there are [several shells available](https://code.visualstudio.com/docs/editor/integrated-terminal#_configuration): *Windows Command Line*, *PowerShell*, *Bash*, and *Git Bash*, which may be specified in [User Settings](https://code.visualstudio.com/docs/getstarted/settings).
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/012.png)

6. Run the following command based on the [prescribed template](https://stackoverflow.com/questions/46671308/how-to-create-a-java-maven-project-that-works-in-visual-studio-code/46727175#46727175) to create a new Maven project.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/013.png)

    ```
    mvn archetype:generate -DgroupId=com.yourcompanyname.yourappname -DartifactId=yourappname -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
    ```

7. The skeleton project build process may take up to minutes, if it is first ever Maven build on the machine. A successful build will be returned with the following message.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/015.png)


# [CONFIGURE SKELETON PROJECT](https://stackoverflow.com/a/46727175)
1. Switch folder by [opening folder](#create-a-skeleton-project) to the folder of the new project.

2. As soon as the folder is opened, the project will undergo initialization process. After completion, the [side bar](https://code.visualstudio.com/docs/getstarted/userinterface) shall looks something like this.  
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/016.png)

3. Create *tasks.json* - Open *Command Palette* by either a. hotkey **F1**, b. hotkey **Ctrl** + **Shift P**, or c. **View** > **Command Palette…**.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/017.png)

4. The following popup palette will appear at top center of VS Code window.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/018.png)

5. Type the following command, and press **Enter** key.
    ```
    Tasks: Configure Task
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/019.png)

:bookmark_tabs:Common follow-up command(s) may pop up and available for selection:bookmark_tabs:

6. Then type the following command, and press **Enter** key.  
    ```
    Create tasks.json file from template
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/020.png)

7. Then type the following command, and press **Enter** key.  
    ```
    maven Executes common maven commands
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/021.png)

8. The file [tasks.json](https://code.visualstudio.com/Docs/editor/tasks) is created at once.
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/022.png)

9. Add the following new item to tasks.json array, and save file.
    ```
    {
      "label": "compile",
      "type": "shell",
      "command": "mvn -B compile",
      "group": "build"
    },
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/023.png)

10. Click [pom.xml](https://maven.apache.org/guides/introduction/introduction-to-the-pom.html#What_is_a_POM
) on the side bar.
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/024.png)

11. Add the [following attribute](https://maven.apache.org/plugins/maven-compiler-plugin/examples/set-compiler-source-and-target.html) to avoid [mvn compilation error](https://github.com/spring-guides/gs-maven/issues/21) and enable newer Java framework features, such as lambda expression.
    ```
    <properties>
    <maven.compiler.source>1.8</maven.compiler.source>
    <maven.compiler.target>1.8</maven.compiler.target>
    </properties>
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/025.png)

12. *(optional)* If your JRE version is newer, consider setting to [higher Java Compiler Compliance level](https://www.eclipse.org/eclipse/news/4.8/jdt.php#Java10) than 1.8 to avoid compilation warning like *The compiler compliance for JRE 10 is used*, although it is optional.
    ```
    <properties>
    <maven.compiler.source>9</maven.compiler.source>
    <maven.compiler.target>9</maven.compiler.target>
    </properties>
    ```

    ```
    <properties>
    <maven.compiler.source>10</maven.compiler.source>
    <maven.compiler.target>10</maven.compiler.target>
    </properties>
    ```

13. Compile - Again, open *Command Palette*, type the following command, and hit **Enter** key.
    ```
    Tasks: Run Build Task
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/026.png)

14. Then type the following command, and press **Enter** key.  
    ```
    Compile
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/027.png)

15. Then type the following command, and press **Enter** key.  
    ```
    Continue without scanning the task output
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/028.png)

16. On the pop-up *Integrated Terminal*, verify the build is successful.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/029.png)

17. Press **F5** key to launch the debugger. During the first-time launch, select **Java** for the following pop-up query.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/030.png)

18. Verify the *Hello World!* message appears on the *[Debug Console](https://code.visualstudio.com/Docs/editor/debugging#_debug-console-repl)*.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/031.png)

19. *(optional)* When launching console application in debug mode, there are three [console options](https://code.visualstudio.com/docs/editor/debugging#_launchjson-attributes) 1. internalConsole, 2. integratedTerminal, or 3. externalTerminal. This can be configured in *launch.json*. As seen below, there are two debug launch modes, each with its own console option. For consistency, consider assign same option for both launch modes.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/032.png)
    + Internal Console:
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/033.png)    
    + Integrated Terminal:
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/034.png)    
    + External Terminal:
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/035.png)    

