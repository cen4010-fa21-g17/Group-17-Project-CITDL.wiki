## Overview
**We will do the following:**
- [ ] [Part 1: Download and install the GitHub (GUI Application)](https://github.com/cen4010-fa21-g17/Group-17-project/wiki/How-To-Set-Up-and-Use-Git-%26-GitHub-%28GUI-Option%29/_edit#part-1-download-and-install-github-desktop)
- [ ] [Part 2: Fork and clone the team website repository to your repository](https://github.com/cen4010-fa21-g17/Group-17-project/wiki/How-To-Set-Up-and-Use-Git-&-GitHub-(GUI-Option)#part-2-fork-and-clone-the-team-repository)
- [ ] [Part 3: Edit and merge your work back to the team repository](https://github.com/cen4010-fa21-g17/Group-17-project/wiki/How-To-Set-Up-and-Use-Git-%26-GitHub-%28GUI-Option%29/_edit#part-3-edit-commit-and-merge-your-changes-to-the-remote-repository)

## Part 1: Download and install GitHub Desktop

1. Download the desktop application from [desktop.github.com](https://desktop.github.com/)
2. Install it. (If you run into trouble, refer to [GitHub Docs - Installing and authenticating](https://docs.github.com/en/desktop/installing-and-configuring-github-desktop/overview/getting-started-with-github-desktop#part-1-installing-and-authenticating))
3. Follow the program's instructions for

## Part 2: Fork and clone the team repository

1. Sign in to GitHub through GitHub Desktop.

![GitHub Desktop sign-in](https://github.com/cen4010-fa21-g17/Group-17-project/blob/cd0524d5390d31cdd7225e0efb8abca8b2f641b0/github-deskto-howto/Screen%20Shot%202021-09-02%20at%206.52.12%20PM.png)

2. Enter the login information you used to create your individual GitHub account.

![Configure Git](https://github.com/cen4010-fa21-g17/Group-17-project/blob/cd0524d5390d31cdd7225e0efb8abca8b2f641b0/github-deskto-howto/Screen%20Shot%202021-09-02%20at%206.52.34%20PM.png)

***
**IMPORTANT:** At this point, you should have already added the team's GitHub organization ([cen4010-fa21-g17](https://github.com/cen4010-fa21-g17)) to your account.
***

3. Begin typing the course number in the text field as shown below. Select, **cen4010-fa21-g17/Grou-17-project** and click **Clone cen4010-fa21-g17/Grou-17-project**.

![Clone cen4010-fa21-g17/Grou-17-project](https://github.com/cen4010-fa21-g17/Group-17-project/blob/cd0524d5390d31cdd7225e0efb8abca8b2f641b0/github-deskto-howto/Screen%20Shot%202021-09-02%20at%206.53.38%20PM.png)

4. By default, cloned repositories are stored in a folder called _GitHub_ usually in the _Documents_ folder. Otherwise, you can choose your own file path. Click **Clone**.

![Clone](https://github.com/cen4010-fa21-g17/Group-17-project/blob/cd0524d5390d31cdd7225e0efb8abca8b2f641b0/github-deskto-howto/Screen%20Shot%202021-09-02%20at%206.58.19%20PM.png)

You should immediately see that there are no local changes. This means you now have a clean copy on your computer (local) for you to track the changes (which are done in the background by Git) that you make to `commit` and `push` later on.

Now you will create a new Branch. The purpose is to keep the main copy of the repository unaltered by any potential changes (usually unwanted changes to prevent adding bugs and broken code to the **main** or **Default Branch**). Once your changes are complete and tested for bugs, you will `merge` the secondary branch with **main**.

5. Click on **Current Branch: main** tab, then click **New Branch**.

![Create a New Branch](https://github.com/cen4010-fa21-g17/Group-17-project/blob/cd0524d5390d31cdd7225e0efb8abca8b2f641b0/github-deskto-howto/Screen%20Shot%202021-09-02%20at%206.59.55%20PM.png)

6. Name the branch. (Example: 'update' or 'change-one' Use a hyphen `-` for a name with more than one word.)

![Create and name the new branch](https://github.com/cen4010-fa21-g17/Group-17-project/blob/7e7c87380c89171edb9f3a68236c9fd268d9b8d7/github-deskto-howto/9211EA25-F2A7-497A-81AE-C9784283E6CF.png)

Because you have created a Branch for your **local** copy of the repository on your computer, you need to publish this change to the **remote** repository, which is the repository at github.com.

7. Simply click, **Publish branch**. And from here you make your changes to the copy on your computer.

![Publish the new branch](https://github.com/cen4010-fa21-g17/Group-17-project/blob/0aed50a9bff052194b6d83b0e200df9aae6776b5/github-deskto-howto/B4EDBB74-99A8-4537-9A31-1ACDA486DB09.png)

You should see an option to **Create Pull Request**. 

![Create Pull Request](https://github.com/cen4010-fa21-g17/Group-17-project/blob/df615ba1fa469fed91bc58532c448f29bc2a37d0/github-deskto-howto/BA100483-1B90-48B0-A0CA-8A6FC9E153D1.png)

At this point, you can make the changes to the files in your **local** copy. You will not create a pull request until you have finalized all your changes. It is good practice that after editing several lines of code to `commit` the changes. The whole purpose of utilizing Git and GitHub together is to maintain version control of changes backward and forward in time. The more changes you make to several lines of code, the more commits you will want to make along the way. Commits are to software development projects as Command + Save (or Control + Save) is to a file.

Notice in the image above that I can open a code editor by clicking **Open in Visual Studio Code** in my case for this demonstration. However, you can use whatever default editor shows up in GitHub Desktop on your computer or you can bypass it altogether by opening an editor and navigating to the folder (directory) on your computer that contains the local repository. Either achieves the same result.

***
Note: We can make several commits for several changes over the course of writing code without having to push the commits right away to the **remote** repository. In fact, it is common practice. Just make sure that at the end of a long session of many commits to push them all before walking away from your computer for the sake of good practice; that is, to maintain redundancy of the code. Another way to state this is to keep the local and remote repositories "even" with each other.
***

## Part 3: Edit, commit, and merge your changes to the remote repository

#### Steps Summary:
* Edit a file in the **local** folder (directory).
* Commit the change(s).
* Merge the commit(s) to the **main** branch.

1. Open a code editor and navigate to the folder containing the **local** repository. (Or you can click the button within GitHub Desktop that begins with **Open in...**, if the option is available for you to launch your preferred code editor on your computer. If so, by clicking it, your editor will load the repository for you to edit right away.)

2. 




***
### Next: [How To Upload My Page To My FAU LAMP Account](https://github.com/cen4010-fa21-g17/Group-17-project/wiki/How-To-Upload-My-Page-To-My-FAU-LAMP-Account)
***