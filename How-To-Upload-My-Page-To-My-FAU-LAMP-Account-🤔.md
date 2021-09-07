## Overview
We will do the following:
- [ ] Part 1: Download the team repository and modify the file structure.
- [ ] Part 2: Update the links in your profile source code for seamless web navigation.
- [ ] Part 3: Upload your now edited local copy to the root of your FAU LAMP server and test for rendering.


> 🧑‍💻  **IMPORTANT:** This how-to assumes that you have completed the following for Milestone 0: 
> 1. You know how to access your virtual FAU Windows 10 desktop in VMWare Horizon Client. (Technically, an implied task.)
> 2. You have completed your individual task in Jira. That is, you have logged into your LAMP server account through PuTTY (SSH) to change your password. If you have not, you will need to do so before beginning this how-to module. For guided instructions on changing your SSH server password, utilize this [video guide](https://www.youtube.com/watch?v=ORX7Ib2iqb4) by one of our peers in this course. Upon completion, set your individual subtask to 'Done'. (See the Parent issue under Milestone 0 [Set up group and individual LAMP server and MySQL account](https://group-17.atlassian.net/browse/G17CEN4010-8?atlOrigin=eyJpIjoiNjMyY2QxMDNhMDVlNDZiNjg2MzE1ZTM5NzM0YWQ5MDciLCJwIjoiaiJ9). Within the parent task is a sublist of 'Child issues' (subtasks). Update your task, then resume this how-to.)

## Part 1: Download the team repository and modify the file structure.

1. Log into your FAU Windows 10 virtual desktop.

2. a) Use the **Windows** key or click and search for the program _WinSCP_ and open it to see something like the following. b) Login with your login information.

![search WinSCP](https://github.com/cen4010-fa21-g17/Group-17-project/blob/14daea79d4de454596819395eea8ae9557dc6464/lamp-upload-howto/1-open-winscp.png)

![WinSCP opened](https://github.com/cen4010-fa21-g17/Group-17-project/blob/10017f09b9750bd988a0886ceb9373bbb4658432/lamp-upload-howto/2-input-individual-login-info.png)

3. Set _WinSCP_ aside for a moment. Go to the team GitHub repository. Click the green **Code** button drop-down and click **Download ZIP**.

![Download team repo zip file](https://github.com/cen4010-fa21-g17/Group-17-project/blob/10017f09b9750bd988a0886ceb9373bbb4658432/lamp-upload-howto/3-download-team-repo-zip-file.png)

4. a) Unzip it and b) drag the folder within it to the desktop. c) Open it and then open the _team_ folder where you added your modified `.html` member profile.

5. Drag and drop your file one directory back, which is the _Group-17-project-main_ folder. I will refer to this folder hereon as _root_.

6. In the _root_, is the `index.html` file. Rename it _team-index_ without adding the file extension `.html`. (The Windows file system handles it automatically.) The purpose is to prevent the team page from loading on your server. We put your profile page in its place.

Your _root_  (aka _Group-17-project-main_)file contents should look like the image below. (Don't worry about the casing of your name. We're about to rename it.)

![Fully restructured root folder](https://github.com/cen4010-fa21-g17/Group-17-project/blob/10017f09b9750bd988a0886ceb9373bbb4658432/lamp-upload-howto/4-restructured-root-folder.png)

7. Finally, rename your profile as _index_.

- [x] Part 1: Download the team repository and modify the file structure.

## Part 2: Update the links in your profile source code for seamless web navigation.

1. Right-click on your file now named _index_ and open it with the editor **Brackets** as shown in the image below. (If, for some reason, the program doesn't show up for you as a default, search for it manually to open the file.)

![Open index file](https://github.com/cen4010-fa21-g17/Group-17-project/blob/10017f09b9750bd988a0886ceb9373bbb4658432/lamp-upload-howto/5-open-index-file-to-edit.png)

2. Look for lines 21-35 between the comments `<!--Navigation-->` and `<!--Masthead-->`.

3. Copy the code snippet below and replace lines 21-35 with the snippet. It will connect our individual profile pages with the team's main web page.

```html
<nav class="navbar navbar-expand-lg navbar-dark fixed-top" id="mainNav">
    <div class="container">
        <a class="navbar-brand" href="https://lamp.cse.fau.edu/~cen4010_fa21_g17/index.html#page-top"><img src="assets/img/navbar-logo.png" alt="..." /></a>
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarResponsive" aria-controls="navbarResponsive" aria-expanded="false" aria-label="Toggle navigation">
            Menu
            <i class="fas fa-bars ms-1"></i>
        </button>
        <div class="collapse navbar-collapse" id="navbarResponsive">
            <ul class="navbar-nav text-uppercase ms-auto py-4 py-lg-0">
                <li class="nav-item"><a class="nav-link" href="https://lamp.cse.fau.edu/~cen4010_fa21_g17/index.html#about">About</a></li>
                <li class="nav-item"><a class="nav-link" href="https://lamp.cse.fau.edu/~cen4010_fa21_g17/index.html#team">Team</a></li>
            </ul>
        </div>
    </div>
</nav>
```

> 🧑‍💻 **IMPORTANT:** There are some additional links that need to be addressed. But it will be handled on my end of this process for Milestone 0. This how-to addresses what could only be done by each team member. Expect future updates that will require you to revisit your profile page's source code. It may be minor changes and bug fixes.

- [x] Part 2: Update the links in your profile source code for seamless web navigation.

## Part 3: Upload your now edited local copy to the root of your FAU LAMP server and test for rendering.

1. Return to _WinSCP_ to look at the right-hand side of the two window panes. You should see a folder _public_html_. Double-click to open it. 

2. Return to Windows navigator. a) Select all of the files in the _Group-17-project-main_ folder (aka _root_). b) Drag and drop them into the _public_html_ folder in _WinSCP_ (the actual _root_  directory of your LAMP server). More to the point, the _public_html_ is the public root directory from which your page can be viewed on the web.

The result should look like this.

![WinSCP upload finalized](https://github.com/cen4010-fa21-g17/Group-17-project/blob/10017f09b9750bd988a0886ceb9373bbb4658432/lamp-upload-howto/6-winscp-upload-finalized.png)

3. Open a browser tab and navigate to your page to make sure it loads (renders) to look something like this template version I gave you in the previous how-to. Yours should reflect the changes that you made.

![Rendering check](https://github.com/cen4010-fa21-g17/Group-17-project/blob/10017f09b9750bd988a0886ceb9373bbb4658432/lamp-upload-howto/7-rendering-check.png)

> 🧑‍💻 **IMPORTANT:** If you at this point you see things that appear to be "broken" on your profile page, then return to the team GitHub. Click on the **Issues** tab where you can create an Issue. Take screenshots of the parts of your page that aren't loading properly. You can drag and drop the images right into the text field of the issue's editor. Add (type in) any necessary details as best you can. 

> 📝  **Note:** The issues tab is how we will address development issues and bugs from hereon to formalize issue tracking and resolution. Beyond technical issues, hit me up in the group chat or email me.

- [x] Part 3: Upload your now edited local copy to the root of your FAU LAMP server and test for rendering.