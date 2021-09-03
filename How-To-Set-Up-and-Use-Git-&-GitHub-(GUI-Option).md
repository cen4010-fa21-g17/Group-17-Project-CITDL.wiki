## Overview
**We will do the following:**
- [ ] Part 1: Download and install the GitHub (GUI Application)
- [ ] Part 2: Fork and clone the team website repository to your repository
- [ ] Part 3: Edit and merge your work back to the team repository

***
NOTE: To keep this document brief, I will refer you to the source documentation wherever possible in the following steps.
***
## Part 1: Download GitHub Desktop

1. Download the desktop application from [desktop.github.com](https://desktop.github.com/)
2. Install it. (If you run into trouble, refer to [GitHub Docs - Installing and authenticating](https://docs.github.com/en/desktop/installing-and-configuring-github-desktop/overview/getting-started-with-github-desktop#part-1-installing-and-authenticating))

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

## Part 3: Edit and merge your changes to the remote repository

From here let us assume that you have completed some changes and want to `merge` the temporary branch you created in [Part 2](https://github.com/cen4010-fa21-g17/Group-17-project/wiki/How-To-Customize-My-Member-Page/_edit#part-2-fork-and-clone-the-team-repository) with the **main** branch. This process is achieved by creating a pull request. **Create Pull Request** occurs in two sequential steps: 
1. It pushes the **local** changes on the temporary branch to the remote temporary branch of the same name.
2. It allows you to review the changes you've made on the temporary branch, merge it into the **main** branch, and delete the temporary branch.
___
NOTE: The changes that you need to make for the team website will be addressed in the next how-to. My advice is to stick with the remainder of this how-to, _then_ move on to apply what we are about to review. The goal is to give you a start-to-finish big picture so that you see how the technology works together; that is, Git, GitHub, and your editor of choice. I believe this approach is best at this point because the actual changes needed will deviate too far from the purpose of this tree part how-to
___

1. Now that we have completed our hypothetical changes, we are going to create a `pull` request.



***
### Next: [How To Edit and Upload My Page To My FAU LAMP Account](https://github.com/cen4010-fa21-g17/Group-17-project/wiki/How-To-Prepare-and-Upload-My-Page-To-My-LAMP-Account)
***