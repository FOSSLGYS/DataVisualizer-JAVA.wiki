## Download/Setup/Run Instructions -- Java

### Step 1: Getting the repository to your GitHub Web Account (fork)
* Go to [https://desktop.github.com/](https://desktop.github.com/) and download the GitHub Desktop. GitHub Desktop is currently available for Windows and Mac. Install GitHub Desktop. The rest of this tutorial is written considering you have GitHub Desktop installed on your system. For Linux based systems you may need to setup a CLI based environment. More information can be found here: [https://help.github.com/articles/set-up-git/#platform-linux](https://help.github.com/articles/set-up-git/#platform-linux)
* If you dont already have a GitHub account, create a free web based account here: [https://github.com/](https://github.com/)
* Sign in to your GitHub account at [https://github.com/](https://github.com/)
* Go to the GHCFOSS Account at [https://github.com/GHCFOSS](https://github.com/GHCFOSS) and select the DataVisualizer-JAVA repository
* On the repository's page, you will see a "Fork" button at top right. Clicking the "Fork" button will clone the project to your own GitHub account. The number next to the "Fork" button indicates how many people have forked the project. Click "Fork".
* Go back to your own web account and verify that you now have DataVisualizer-JAVA repository.

### Step 2: Getting the repository to your local machine via GitHub Desktop (clone)
* Open GitHub Desktop application. For the first time, it will ask you for login information. Provide the same user name and password as you have used for your GitHub web based account. This will connect the GitHub Desktop instance to your web based account.
* We want to download the repository on our local machine so that we may run the project and/or make changes to the code. Click the "+" sign on the top left corner of GitHub Desktop. Select the "Clone" option. You will see all the repositories currently in your GitHub web account. If you have just created the account in step 1 and followed all the steps, you will see only DataVisualizer-JAVA repository. Select DataVisualizer-JAVA and click the check mark at the bottom. Next you will select a folder to download the repository. GitHub Desktop will download the repository in your specified folder.

### Step 3: Running/Updating the Project (NetBeans)
The project has been developed using NetBeans 8.0.2 IDE and the instructions in this section are specific to it. You can download NetBeans for free from [https://netbeans.org/downloads/](https://netbeans.org/downloads/). It is possible to update the project using other IDE's or Java CLI, but it will be something you will have to explore/figure out on your own. Internet is an excellent resource!


1. Open NetBeans IDE
2. Choose File > New Project 
3. Choose Java > Java Project with Existing Sources. Click Next. 
4. Type a project name
5. Click Next to advance to the Existing Sources page of the wizard.
6. In the Source Package Folders pane, click Add Folder. Then navigate to folder which you had previously selected in GitHub Desktop to download the repository. Select the "src" folder, click Open. 
7. The "src" folder path will appeaer in the Source Package Folders pane. Click Finish. 
8. Hit F6 or click the green arrow button on the top of the IDE. This will run the project for you. You will see the string "Hello GHC2015!" in the output console and the frame "DS Selector" will appear.
9. Play, update, have fun!

### Step 4: Submitting Changes for the Project/Repository (pull request)
* Once you are done with your intended updates/changes, open the GitHub Desktop.
* You will see your updated files in the "changes" pane with the updates highlighted. At the very top, you should also see "X uncommitted changes" (X being the number of edits you made) next to the "History" tab.
* If you are happy with your edits, add a summary and description of the changes and click the check mark next to "Commit to master" at the bottom of the screen. This commits the changes to your local repository. The "X uncommitted changes" should no read "No uncommitted changes".
* Next step is to submit a pull request so that the owners of the remote repository (GHCFOSS) can look at your changes and either, provide feedback, or, add them to the repository.
* Click "Pull Request" at the top right corner of GitHub Desktop. A pane will slide in that states "from master into GHCFOSS/master". The summary and description fields should already be pre-populated with the same summary and description that you provided for your commit. Click the check mark next to "Send pull request".
* After the pull request is submitted you will see the message "Pull request created Nice!" and a "view it on GitHub" link. You can click the link to see the pull request in your GitHub Web Account. You should also see the message "Only those with write access to this repository can merge pull requests.", which means that the request is now visible to GHCFOSS and they will be providing feedback soon!

THAT'S ALL FOLKS!



