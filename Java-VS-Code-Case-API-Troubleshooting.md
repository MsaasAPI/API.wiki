| [⏮API Prev](https://github.com/MsaasAPI/API/wiki/Java-VS-Code-Case-API-Sample-Application) | [API Next⏭](https://github.com/MsaasAPI/API/wiki/Get-Started-with-Skeleton-Project) |
| --- | --- |


📑This list is NOT intended to be exhaustive.📑
# CONTENTS
+ [Dependency Resolution Issue](#dependency-resolution-issue)  
+ [GIT Detached HEAD](#git-detached-head)
+ [Log4j StaticLoggerBinder Loading Warnings](#log4j-staticloggerbinder-loading-warnings)
+ [Logger Appenders Not Found](#logger-appenders-not-found)
+ [Classpath Is Incomplete](#classpath-is-incomplete)
+ [Next Step](#next-step) *<sup>optional</sup>*


# COMMON ISSUES
### Dependency Resolution Issue
+ Symptom: In spite of correct dependency entry in pom.xml, the following error occurs in code.
    ```
    [Java] The import xxx cannot be resolved
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/052.png)
+ Suggestions
    + Restart VS Code.
    + [Clean the workspace directory](https://github.com/redhat-developer/vscode-java/wiki/Troubleshooting#clean-the-workspace-directory).

### GIT Detached HEAD
+ Symptom:  
    When running GIT command:
    ```
    git status
    ```
        
    It returns:
    ```
    HEAD detached at b9aee7d
    nothing to commit, working tree clean
    ```
    
    When running GIT command:
    ```
    git merge
    ```
        
    It returns:
    ```
    fatal: No current branch.
    ```
    
    When running GIT command:
    ```
    git symbolic-ref HEAD
    ```
        
    It returns:
    ```
    fatal: ref HEAD is not a symbolic ref
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/053.png)
+ Analysis: per [Stack Overflow article](https://stackoverflow.com/a/5772882): HEAD is the symbolic name for the currently checked out commit. When HEAD is not detached (the “normal”1 situation: you have a branch checked out), HEAD actually points to a branch’s “ref” and the branch points to the commit. HEAD is thus “attached” to a branch. When HEAD is detached, it points directly to a commit—instead of indirectly pointing to one through a branch. You can think of a detached HEAD as being on an unnamed branch.
+ Suggestions: Run the following commands per [same Stack Overflow article](https://stackoverflow.com/a/5772882).
    ```
    git branch temp
    git checkout temp
    git log --graph --decorate --pretty=oneline --abbrev-commit master origin/master temp
    git diff master temp
    git diff origin/master temp
    git branch -f master temp
    git checkout master
    git branch -d temp
    git push origin master
    ```

### Log4j StaticLoggerBinder Loading Warnings
+ Symptom: When running console debugger, the following warning appears.
    ```
    SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
    SLF4J: Defaulting to no-operation (NOP) logger implementation
    SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/055.png)
+ [Suggestions](https://stackoverflow.com/a/21787813): Add following dependency to pom.xml.
    ```
    <dependency>
    <groupId>org.slf4j</groupId>
    <artifactId>slf4j-log4j12</artifactId>
    <version>1.7.25</version>
    </dependency>
    ```

### Logger Appenders Not Found
+ Symptom: When running console debugger (especially after resolving [StaticLoggerBinder Loading issue](#log4j-staticLoggerBinder-loading-warnings), the following warning appears.
    ```
    log4j:WARN No appenders could be found for logger (adal4jPii.class com.microsoft.aad.adal4j.AuthenticationContext).
    log4j:WARN Please initialize the log4j system properly.
    log4j:WARN See http://logging.apache.org/log4j/1.2/faq.html#noconfig for more info.
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/056.png)
+ [Suggestions](https://stackoverflow.com/a/12532442): Add following snippets to Program.java.
    ```
    import org.apache.log4j.BasicConfigurator;
    BasicConfigurator.configure();
    ```


# CLASSPATH IS INCOMPLETE
+ [Symptom](https://github.com/redhat-developer/vscode-java/wiki/%22Classpath-is-incomplete%22-warning): When running console debugger (or simply open Program.java or App.java), the following warning appears.
    ```
    Classpath is incomplete. Only syntax errors will be reported.
    ```
    ![](https://user-images.githubusercontent.com/148698/37247458-ac9336c8-2480-11e8-85fa-f80ee427b268.png)
+ Suggestions: If this happens after following [this wiki page](https://github.com/MsaasAPI/API/wiki/Get-Started-with-Skeleton-Project) to set up a skeleton project, it is possible some step(s) is missing, especially if the first two steps of [Configure Project](https://github.com/MsaasAPI/API/wiki/Get-Started-with-Skeleton-Project#configure-skeleton-project) is missing. Cleanest approach might be start over the project initialization process.


# NEXT STEP
1. *<sup>optional</sup>* In case interested, [Start Java Project from Scratch](https://github.com/MsaasAPI/API/wiki/Get-Started-with-Skeleton-Project) might be useful for the reader to start a brand new Java project in VS Code.