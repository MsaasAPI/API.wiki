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