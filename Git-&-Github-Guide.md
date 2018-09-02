Please make sure you have git installed on your MAC or PC before using this guide. Git can be downloaded from [here](https://git-scm.com/downloads).

## Cloning a GitHub Repository
1. To clone a repository from GitHub, navigate to the main page of the repository on GitHub and click on **Clone or download**.

![](https://github.com/cs327e-fall2018/snippets/blob/master/Screenhots/Clone_Download.PNG)

2. Once the dialog box opens, click on the copy button.

![](https://github.com/cs327e-fall2018/snippets/blob/master/Screenhots/Copy_Button.PNG)

3. Next, open Git Bash on Windows or Terminal on Mac.
4. Navigate to the location you want to clone the repository.
- To list the files in the current directly, type `ls` and press **Enter**.
- To change the current directory, type `cd` followed by the location of desired directory. For example, if the current directory has a folder named **CS372E** and **CS327E** in turn contains the folder **Assignment_1**, then the command would be `cd CS327E\Assignment_1` on Windows and `cd CS327E/Assignment_1` on MAC.
5. Once you have navigated to the desired location, enter the following command by replacing `[INSERT CLONE LINK HERE]` with the link you copied for your repository and press **Enter**:
`git clone [INSERT CLONE LINK HERE]`

## Creating README.md
1. Navigate to the main page of your repository on GitHub and click on Add README.

![](https://github.com/cs327e-fall2018/snippets/blob/master/Screenhots/Add_README.PNG)

2. Once the text editor has opened, you can edit the README to enter your team information as follows:\
&nbsp;&nbsp;`[INSERT TEAM NAME]`\
&nbsp;&nbsp;`[INSERT PARTNER ONE'S NAME]`\
&nbsp;&nbsp;`[INSERT PARTNER ONE'S EMAIL]`\
&nbsp;&nbsp;`[INSERT PARTNER TWO'S NAME]`\
&nbsp;&nbsp;`[INSERT PARTNER TWO'S EMAIL]`\
For example:\
&nbsp;&nbsp;`Alpha1`\
&nbsp;&nbsp;`William Chia`\
&nbsp;&nbsp;`william.chia@utexas.edu`\
&nbsp;&nbsp;`Prithvi Chowhan`\
&nbsp;&nbsp;`chowhan@utexas.edu`\
**Please follow the exact format as specified above without any extra editing as we may use automated grading scripts to check for your details.**

3. Once you have input all your details, click on **Commit New File** at the bottom of the page.

![](https://github.com/cs327e-fall2018/snippets/blob/master/Screenhots/Commit_New_File.PNG)

## Committing and Pushing to Repository
1. To create a commit, navigate to the repository you cloned on your device and add all the desired files you wish to be committed using the `git add` command. For example, `git add cs327e.txt` will add **cs327e.txt** to the commit. If you want to add all the files in the current directory to your commit, you can use `git add .`.
2. Next, create the commit using the `git commit` command followed by a short message describing the commit. For example, `git commit -m "First Commit"`.
3. Once you have created the commit, type `git push` and press **Enter**. At this stage you may be asked yo enter your GitHub username and password. Please enter them when prompted. Note: While entering the password on the command line you will not be able to see asterisks as you normally see in other inputs of password. If you're using Git Bash, a dialog box may open up prompting you for the password.
4. Once the authentication process is done, your commit will be pushed to your repository.

## Resolving Merge Conflicts
You can find out what a merge conflict is [here](https://imagej.net/Git_Conflicts).
**It is always advised in this class to use `git pull` before pushing your changes to you remote repository on GitHub so that your local repository is up to date with the remote one. This will greatly reduce the chances of a merge conflict**.
1. To find the files that have a merge conflict, navigate to you repository on the command line and type `git status`. This  will list out the current status of the local repository by comparing it with the remote one. The section name `both modified:` will list the files that have a merge conflict.
2. Open the files that have a merge conflict in your desired editor and look for the `<<<<<<<`, `=======` & `>>>>>>>`. The text between these indicators will highlight the merge conflicts.
3. The text between `<<<<<<<` & `=======` will hightlight your changes and the text between `=======` & `>>>>>>>` will highlight the changes made by somebody else.
4. To resolve the conflict, choose the changes you want to keep and delete the other changes along with `<<<<<<<`, `=======` & `>>>>>>>`. 
5. Next follow the same process of adding, committing and pushing to resolve the merge conflict.\
&nbsp;`git add .`\
&nbsp;`git commit -m "[INSERT COMMIT MESSAGE HERE]"`\
&nbsp;`git push`