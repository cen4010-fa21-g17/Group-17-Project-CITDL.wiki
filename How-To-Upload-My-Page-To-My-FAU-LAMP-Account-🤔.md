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

2. Use the **Windows** key or click and search for the program _WinSCP_ and open it to see something like the following.

![search WinSCP](1)
![WinSCP opened](2)

Set _WinSCP_ aside for a moment.

3. Set _WinSCP_ aside for a moment. Go to the team GitHub repository. Click the green **Code** button drop-down and click **Download ZIP**.

4. a) Unzip it and b) drag the folder within it to the desktop. c) Open it and then open the _team_ folder where you added your modified `.html` member profile.

5. Drag and drop your file one directory back, which is the _Group-17-project-main_ folder. I will refer to this aforementioned folder hereon _root_.

6. In the _root_, is the `index.html` file. Rename it _team-index_ without adding the file extension `.html`. The Windows file system handles it automatically.

Your _root_  (aka _Group-17-project-main_) should look like in the image below. (Don't worry about the casing of your name. We're about to rename it.)

![Fully restructured root folder](4)

7. Finally, rename your profile as _index_. Hereon, we'll refer to your profile as _index_.

- [x] Part 1: Download the team repository and modify the file structure.

## Part 2: Update the links in your profile source code for seamless web navigation.

1. Right-click on the _index_ file and open it with the **Brackets** as shown in the image below. (If for some reason the program doesn't show up for you as a default, search for it manually to open the file.)

![Open index file](5)

2. Copy the team URL: `https://lamp.cse.fau.edu/~cen4010_fa21_g17/index.html` and we will paste it in a few key pieces of `HTML` code.

3. Go to line 23 and look for the small highlighted portion shown below.

![#top-page highlight](6)

4. Within the `<a></a>` tags of line 23, set the cursor right before the hashtag that precedes `page-top` and Ctrl + Paste the team URL. Make sure it looks like below.

> 📝 **Note:** You can simply copy-paste the code snippets if you find it to be easier. But do so with care so as not to alter any surrounding code.

```html
     <a class="navbar-brand" href="https://lamp.cse.fau.edu/~cen4010_fa21_g17/index.html#page-top"> ...
```
5. Next, find lines 30-31. I'll demonstrate modifying line 30. Repeat the next step (Step 6) for Line 31.

6. Like Step 4, but this time within the `<li</li> tags, Ctrl + Paste the team URL. The outcome should be as follows.

```html
     <li class="nav-item"><a class="nav-link" href="https://lamp.cse.fau.edu/~cen4010_fa21_g17/index.html#about">About</a></li>
     <li class="nav-item"><a class="nav-link" href="https://lamp.cse.fau.edu/~cen4010_fa21_g17/index.html#team">Team</a></li>
```
> 📝  **Note:** Don't forget to repeat Step 6 for line 31.

- [x] Part 2: Update the links in your profile source code for seamless web navigation.

## Part 3: Upload your now edited local copy to the root of your FAU LAMP server and test for rendering.