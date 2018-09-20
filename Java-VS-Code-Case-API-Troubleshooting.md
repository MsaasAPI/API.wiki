📑This list is NOT intended to be exhaustive.📑
# CONTENTS
+ [Dependency resolution issue](#dependency-resolution-issue)  
+ [GIT Detached HEAD](#git-detached-head)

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
+ Symptom: When running GIT command:
    ```
    git status
    ```
        
    This returns:
    ```
    HEAD detached at b9aee7d
    nothing to commit, working tree clean
    ```
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/053.png)
+ [Suggestions](https://stackoverflow.com/a/5772882)