This list is NOT intended to be exhaustive.

# Resources
+ [Redhat-Developer/VSCode-Java Troubleshooting](https://github.com/redhat-developer/vscode-java/wiki/Troubleshooting)

# Common Issues
+ Dependency resolution issue, despite the fact that dependency has been introduced in pom.xml.
    + Symptom
        ```
        [Java] The import xxx cannot be resolved
        ```
        ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/052.png)
    + Suggestions
        + Restart VS Code.
        + [Clean the workspace directory](https://github.com/redhat-developer/vscode-java/wiki/Troubleshooting#clean-the-workspace-directory).
+ GIT Detached HEAD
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