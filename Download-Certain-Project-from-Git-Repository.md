# CONTENTS
+ [Motivation](#motivation)
+ [Approaches](#approaches)


# MOTIVATION
Due to the way the repository is structured, when downloading the entire [API](https://github.com/msaasapi/api) or [SB](https://github.com/msaasapi/sb) repository, multiple projects in other languages and irrelevant images are all downloaded in one bundle. The size can exceed 100 MB. Therefore, it might be worthwhile to consider the following approaches to selectively download the exact project folder within the repository.


# APPROACHES
1. There are multiple approaches to accomplish this:
    + Download entire repository: Navigate to [repository home page](https://github.com/MsaasAPI/API), and then click **Clone or download** button to download entire folder. This is NOT advisable due to its huge size (containing many images for wiki pages and projects in multiple programming languages. 
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/057.png)
    + Download specific folder (Demo01) via [SVN](https://stackoverflow.com/a/18194523).
    + Download specific folder (Demo01) via [browser extension/add-on](https://stackoverflow.com/a/33753575). In this article, we will only download via Firefox Add-on [*GitZip for github*](https://chrome.google.com/webstore/detail/gitzip-for-github/ffabmkklhbepgcgfonabamgnfafbdlkn).
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/058.png)
    ![](https://github.com/MsaasAPI/API/blob/master/Java/Images/059.png)

2. Add add-on *GitZip* to Firefox.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/060.png)

3. Navigate to target GitHub repository sub folder, say, [MSaasAPI API - Java Demo01](https://github.com/MsaasAPI/API/tree/master/Java/Demo01) folder. Then click *GitZip* icon on *Address Bar*.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/061.png)

4. For Get Token requirement, click either *Normal* or *Private* option.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/062.png)

5. In the pop-up tab, click **Authorize GitZip** button.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/063.png)
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/064.png)

6. When complete without error, navigate to whichever particular project folder of interest.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/065.png)

7. [Double click on the blank part of the item](https://lh3.googleusercontent.com/GUvvVM2p4eBoQDW4S548vrWBZkC8KW2xrlbjupl3SvioqL1XHG0Qy3tMSI5zfI8nZJ0JflQI=w640-h400-e365).
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/066.png)

8. [Click the *downward arrow*](https://lh3.googleusercontent.com/wtEmjF6lOz3_MtotboW1O4eiywE1f55EF0vaAxwtzJ7qk0QAkVFjrZU522_FTjU3znXxRKXWfw=w640-h400-e365) at bottom right corner of the browser to download the project zip file.
![](https://github.com/MsaasAPI/API/blob/master/Java/Images/067.png)

9. The benefit of taking extension/add-on approach is the tiny file size since only fraction of the repository is downloaded. This way, huge amount of images associated with this repository wiki pages and other project folders associated with different programming languages may be omitted.