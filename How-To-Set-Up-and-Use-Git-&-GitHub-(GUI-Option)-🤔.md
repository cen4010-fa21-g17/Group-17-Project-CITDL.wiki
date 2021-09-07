## Overview
**We will do the following:**
- [ ] [Part 1: Download and install the GitHub (GUI Option)](https://github.com/cen4010-fa21-g17/Group-17-project/wiki/How-To-Set-Up-and-Use-Git-&-GitHub-(GUI-Option)#part-1-download-and-install-github-desktop)
- [ ] [Part 2: Clone the team website repository to your repository](https://github.com/cen4010-fa21-g17/Group-17-project/wiki/How-To-Set-Up-and-Use-Git-&-GitHub-(GUI-Option)#part-2-fork-and-clone-the-team-repository)
- [ ] [Part 3: Edit, commit, and merge your changes to the remote repository](https://github.com/cen4010-fa21-g17/Group-17-project/wiki/How-To-Set-Up-and-Use-Git-&-GitHub-(GUI-Option)#part-3-edit-commit-and-merge-your-changes-to-the-remote-repository)

> 📝 **Note:** _This how-to is based on the macOS version of GitHub Desktop. However, the steps are general enough to apply to the Windows version._

## Part 1: Download and install the GitHub (GUI Option)

1. Download the desktop application from [desktop.github.com](https://desktop.github.com/)
2. Install it. (If you run into trouble, refer to [GitHub Docs - Installing and authenticating](https://docs.github.com/en/desktop/installing-and-configuring-github-desktop/overview/getting-started-with-github-desktop#part-1-installing-and-authenticating)). Follow the program's instructions.

## Part 2: Clone the team website repository to your repository

1. Sign in to GitHub through GitHub Desktop.

![GitHub Desktop sign-in](https://github.com/cen4010-fa21-g17/Group-17-project/blob/cd0524d5390d31cdd7225e0efb8abca8b2f641b0/github-deskto-howto/Screen%20Shot%202021-09-02%20at%206.52.12%20PM.png)

2. Enter the login information you used to create your individual GitHub account.

![Configure Git](https://github.com/cen4010-fa21-g17/Group-17-project/blob/cd0524d5390d31cdd7225e0efb8abca8b2f641b0/github-deskto-howto/Screen%20Shot%202021-09-02%20at%206.52.34%20PM.png)

> 🧑‍💻 **IMPORTANT:** At this point, you should have already added the team's GitHub organization ([cen4010-fa21-g17](https://github.com/cen4010-fa21-g17)) to your account.

3. Begin typing the course number in the text field as shown below. Select, **cen4010-fa21-g17/Group-17-project** and click **Clone cen4010-fa21-g17/Group-17-project**.

![Clone cen4010-fa21-g17/Grou-17-project](https://github.com/cen4010-fa21-g17/Group-17-project/blob/cd0524d5390d31cdd7225e0efb8abca8b2f641b0/github-deskto-howto/Screen%20Shot%202021-09-02%20at%206.53.38%20PM.png)

4. By default, cloned repositories are stored in a folder called _GitHub_ usually in the _Documents_ folder. Otherwise, you can choose your own file path. Click **Clone**.

![Clone](https://github.com/cen4010-fa21-g17/Group-17-project/blob/cd0524d5390d31cdd7225e0efb8abca8b2f641b0/github-deskto-howto/Screen%20Shot%202021-09-02%20at%206.58.19%20PM.png)

You should immediately see that there are no local changes and that you are on the **main** branch in your **local** copy of the **remote** repository.

![No local changes on main branch](https://github.com/cen4010-fa21-g17/Group-17-project/blob/391b110cb87f5667cf1571f4d02b7c9182c70fec/github-deskto-howto/Screen%20Shot%202021-09-02%20at%206.59.18%20PM.png)

This means you now have a clean copy on your computer (local) for you to track the changes. Later on, you will `commit` and `merge` the changes.

Now you will create a new branch. The purpose is to keep the main copy of the repository unaltered by any potential changes (usually unwanted changes to prevent adding bugs and broken code to the **main** or **Default Branch**). Once your changes are complete and tested for bugs, you will `merge` the secondary branch with **main**, which will be explained in Part 3 of this how-to.

5. Click on **Current Branch: main** tab, then click **New Branch**.

![Create a New Branch](https://github.com/cen4010-fa21-g17/Group-17-project/blob/cd0524d5390d31cdd7225e0efb8abca8b2f641b0/github-deskto-howto/Screen%20Shot%202021-09-02%20at%206.59.55%20PM.png)

6. Name the branch. (Example: 'update' or 'change-one' Use a hyphen `-` for a name with more than one word.)

6a. Then click **Create Branch**.

![Create and name the new branch](https://github.com/cen4010-fa21-g17/Group-17-project/blob/7e7c87380c89171edb9f3a68236c9fd268d9b8d7/github-deskto-howto/9211EA25-F2A7-497A-81AE-C9784283E6CF.png)

Because you have created a Branch for your **local** copy of the repository on your computer, you need to publish this change to the **remote** repository, which is the repository at github.com.

7. Simply click, **Publish branch**. And from here you make your changes to the copy on your computer.

![Publish the new branch](https://github.com/cen4010-fa21-g17/Group-17-project/blob/0aed50a9bff052194b6d83b0e200df9aae6776b5/github-deskto-howto/B4EDBB74-99A8-4537-9A31-1ACDA486DB09.png)

You should see an option to **Create Pull Request** where we will stop for now. We will come back to this later in Part 3. 

![Create Pull Request](https://github.com/cen4010-fa21-g17/Group-17-project/blob/df615ba1fa469fed91bc58532c448f29bc2a37d0/github-deskto-howto/BA100483-1B90-48B0-A0CA-8A6FC9E153D1.png)


> 📝 **Note:** At this point, you can make the changes to the files in your **local** copy. You will not create a pull request until you have finalized all your changes. It is good practice that after editing several lines of code to `commit` the changes. The whole purpose of utilizing Git and GitHub together is to maintain version control of changes backward and forward in time. The more changes you make to several lines of code, the more commits you will want to make along the way. Commits are to software development projects as Command + Save (or Control + Save) is to a file.

Notice in the image above that I can open a code editor by clicking **Open in Visual Studio Code**, in my case, for this demonstration because I set it as my default code editor. 

So you have two options:
* You can click the button provided to use whatever default editor shows up in GitHub Desktop on your computer. 
* Or, you can bypass it altogether by opening an editor and navigating to the folder (directory) that contains the **local** repository. 

Both options give the same result.

> 📝 **Note:** We can make several commits for several changes over the course of writing code without having to `push` the commits right away to the **remote** repository. In fact, it is common practice. Just make sure that at the end of a long session of many commits to push them all before walking away from your computer, for example, as good practice. You want to get in the habit of maintaining the redundancy of the code. Another way to state this is to keep the local and remote repositories "even" with each other.

## Part 3: Edit, commit, and merge your changes to the remote repository

### Critical Summary:
* [Edit a file in the **local** folder (directory)](https://github.com/cen4010-fa21-g17/Group-17-project/wiki/How-To-Set-Up-and-Use-Git-&-GitHub-(GUI-Option)-%F0%9F%A4%94#edit-a-file-in-the-local-folder-directory)
* [Commit the change(s)](https://github.com/cen4010-fa21-g17/Group-17-project/wiki/How-To-Set-Up-and-Use-Git-&-GitHub-(GUI-Option)-%F0%9F%A4%94#commit-the-changes)
* [Merge the commit(s) to the **main** branch](https://github.com/cen4010-fa21-g17/Group-17-project/wiki/How-To-Set-Up-and-Use-Git-&-GitHub-(GUI-Option)-%F0%9F%A4%94#merge-the-commits-to-the-main-branch)
***

#### Edit a file in the **local** folder (directory)
1. Open a code editor and navigate to the folder containing the **local** repository. (Or you can click the button within GitHub Desktop that begins with **Open in...**, if the option is available for you to launch your preferred code editor on your computer. If so, by clicking it, your editor will load the repository for you to edit right away.)

2. Expand the _team_ folder where you will see the _member-index-template.html_ file.

![Expanded 'team' Folder](https://github.com/cen4010-fa21-g17/Group-17-project/blob/fb2fd0a06897331a745d9568924ef3ac91b01180/github-deskto-howto/E0AA0345-A282-479A-9E0E-BF715D721CAB_1_105_c.jpeg)

This is the file that you will edit in place, commit, and merge to the team repository.

2a. Before making any changes inside the template, duplicate the file within your editor and rename it with your full name in this format: _first-last_.
 
2b. **Save** the change. 

You should have two files in the _team_ folder: one in your name and the original template.

3. Open your renamed file in the editor.

I added comments within the template that synchronizes with the next set of steps.

> 📝 **Note:** As you edit the file, do not worry about trying to render it in a browser. Due to its location in the _team_ folder, it will not render properly. You will learn how to make changes and see their rendered results at the end of the next how-to.

![Opened 'member-index-template.html' file](https://github.com/cen4010-fa21-g17/Group-17-project/blob/391b110cb87f5667cf1571f4d02b7c9182c70fec/github-deskto-howto/Screen%20Shot%202021-09-03%20at%209.16.39%20PM.png)

All of the places that you need to customize are placed between comments that read like the following general example.

```html
 <!--EDIT ONLY BELOW THIS COMMENT **************************************************-->
  
   This is content.         

 <!--EDIT ONLY ABOVE THIS COMMENT **************************************************-->
```

4. Add a link to your portfolio or blog. (I strongly recommend a site other than your LAMP server site since we need to use it for this course.) If you don't have one, you can delete the entire portion of HTML code as shown in the code snippet below. Otherwise, go ahead and customize this portion in your editor.

**Before**
```html
 <!-- STEP 4: EDIT ONLY BELOW THIS COMMENT **************************************************-->
  
   <a class="btn btn-primary btn-xl text-uppercase" href="https://mysitesheeesh.com">View My [Portfolio/Blog/or delete this code]</a>

 <!--EDIT ONLY ABOVE THIS COMMENT ***********************************************************-->
```

**After**
```html
 <!-- STEP 4: EDIT ONLY BELOW THIS COMMENT **************************************************-->
  
   <a class="btn btn-primary btn-xl text-uppercase" href="https://iamdavidmoore.com">View My Portfolio</a>

 <!--EDIT ONLY ABOVE THIS COMMENT ***********************************************************-->
```

5. Add your full name between the `<h4>` tags, then you only your first name between the `<h3>` tags. (Make sure to remove the brackets.) 

> 🎯 **Update** [4 SEP 2021 12:06 AM]: Modify the `alt="David Moore, Engineer"` to `alt="[your first last name], Engineer"`. 

```html
   <!--STEP 5: EDIT ONLY BELOW THIS COMMENT **************************************************-->
      <!--COLUMN 1 (LEFT COLUMN)-->

                  <img class="mx-auto rounded-circle" src="assets/img/team/5.jpg" alt="David Moore, Engineer" />
                  <h4>[Full Name]</h4>
                  <p class="text-muted">Engineer</p>
              </div>
              <div class="col-sm">
              <h3 class="section-heading text-center">Meet [first name]</h3>
                  <p class="">
```

Steps 6 & 7 are self-explanatory. I left my bio in the template as an example with a note on how to utilize the break tag. (I recommend only using it once to separate a maximum of two modes of thought. Or you can write a full column with no breaks at all.)

8. **Save** your changes to the template file in the editor. And you can quit/close the editor.

9. Next, you will notice that the changes should have appeared in GitHub Desktop as you were editing the file.

By clicking on the file listed in the left pane, all of the recorded changes will appear in the right pane. You should see something like the following.

![Changes in GitHub Desktop Appear](https://github.com/cen4010-fa21-g17/Group-17-project/blob/391b110cb87f5667cf1571f4d02b7c9182c70fec/github-deskto-howto/2DDD557A-D7DA-4C13-91C3-97F86CFC6F88.png)

#### Commit the change(s)
10. Let's `commit` the changes.

10a. You can add a note of changes in the bottom left text field shown in the image above.

10b. Click the button that reads **Commit to [branch-name]** to commit the change.

> 🧑‍💻 **IMPORTANT:** Committing does not mean the **local** copy was added to the **remote** repository. Also, note that until we push the commit(s) to the remote (also called the `origin`) the **local** and **remote** repositories on your temporary branch are considered "uneven." But this unevenness is handled by the next step. Finally, ever since we created the new branch we have been working on that branch. What we do next "pushes" (that is, copies) the changes to the **remote** side of the temporary branch--NOT the **main**. Changes to the **main** will not occur until we fulfill the `merge` operation in the next block of instructions.

11. Click **Push origin**. (Optional: If you go to GitHub in your browser to view the branch you created, you now see the changed files in the `origin`.)

![Push Origin Option](https://github.com/cen4010-fa21-g17/Group-17-project/blob/391b110cb87f5667cf1571f4d02b7c9182c70fec/github-deskto-howto/BEAD8EB7-6E7D-4297-9683-E0A7958E6BC9.png)

#### Merge the commit(s) to the **main** branch

Now you should see an option appear that reads **Create Pull Request** as shown below. 

![Create pull request option in GitHub Desktop](https://github.com/cen4010-fa21-g17/Group-17-project/blob/391b110cb87f5667cf1571f4d02b7c9182c70fec/github-deskto-howto/B80C52E4-7072-4CA9-9F07-0568EEE18D2E.png)

11. Click it and a browser window will open to the remote repository.

![Create pull request in browser on github.com](https://github.com/cen4010-fa21-g17/Group-17-project/blob/391b110cb87f5667cf1571f4d02b7c9182c70fec/github-deskto-howto/125332B2-523C-4D2C-A483-412582B5CAFE_1_105_c.jpeg)

> 📝 **Note:** **Create Pull Request** in a professional setting is where the engineer (you, the junior engineer) and the team lead (sometimes called the "Tech Lead", senior engineer) will review the changes made to the code long before merging it with the **main** branch. It is normally a prolonged process! In our case, we will simply move forward from here with the review aspect as a hypothetical for now.

12. In the browser, go ahead and click the green button, **Create Pull Request**. If successful, the option to `merge` the pull request will appear.

12a. Click **Merge pull request**.

![Merge pull request](https://github.com/cen4010-fa21-g17/Group-17-project/blob/391b110cb87f5667cf1571f4d02b7c9182c70fec/github-deskto-howto/E261E989-2996-4084-96FC-0C6B9427A25C_1_105_c.jpeg)

12b. Select the email you want to associate with the commit, and click **Confirm merge**.

![Confirm merge](https://github.com/cen4010-fa21-g17/Group-17-project/blob/391b110cb87f5667cf1571f4d02b7c9182c70fec/github-deskto-howto/E74E691D-9943-43D3-8CB5-FB76A592F008_1_105_c.jpeg)

13. Finally, in a purple outlined box it reads "Pull request successfully merged and closed." Go ahead and delete the branch by clicking **Delete branch**.

> 📝 **Note:** The temporary branch that you created will be deleted in Step 13.

![Delete branch](https://github.com/cen4010-fa21-g17/Group-17-project/blob/391b110cb87f5667cf1571f4d02b7c9182c70fec/github-deskto-howto/08BDA44C-D49C-42DF-9AD6-60636269F920_1_105_c.jpeg)

14. Remain in the browser for github.com. Click on the far-left tab: **Code**, which will take you to the files we just updated. Above the list of files, you will see that there is only one branch again; the **main** branch. Furthermore, if you click on the folder named _team_, you should see your added file. 

You've completed this how-to! 😎  
***

**In the next how-to we will...**
* Upload your now edited local copy to the **root** of your FAU LAMP server account using the FTP protocol program called _WinSCP_,
* modify the file structure of the uploaded files to ensure proper page rendering,
* and update the links in your page's source code to ensure seamless navigation between your page and the team web page.


***
**Next**: [How To Upload My Page To My FAU LAMP Account](https://github.com/cen4010-fa21-g17/Group-17-project/wiki/How-To-Upload-My-Page-To-My-FAU-LAMP-Account-%F0%9F%A4%94)
***