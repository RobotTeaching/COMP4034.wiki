# If you can already use git, read this first
If you have experience of using git, or other similar version control, then you can skim through most of this page. Some highlights are included at the top here that you need to make sure you have done, so that you can fully engage with the module.
1. You will need access to [CS GitLab](https://projects.cs.nott.ac.uk)! You should sign-in to the CS GitLab server to activate your account. If you receive any kind of error message, fill in [this form](https://forms.cloud.microsoft/e/v5GzenC6T6).
2. Skeleton code is provided on this GitHub page, so you'll need to clone it.
3. Submission code goes onto the CS GitLab, where you will be assigned a team repository.

If you need more detail about any of those steps, you can find it on this page. 

# What is git?
Git is a _version control_ tool: it allows you to track changes to your code and collaborate with team-mates. We will be using the CS GitLab server, which is where you will store your code so you can access it outside of the lab (using git). This page will take you through the git basics you will need to complete this course, although there is further reading at the end of the page if you want to improve your git skills. 

We will go through the following skills:
1. Cloning a git repository
2. Making a new repository in GitLab
3. Linking the repository on the machine (local) to your GitLab repository (remote)
4. Committing code changes to the repository 

Git is installed on all lab machines in CS, including in B85. You may wish to install git on your personal machine so you can work on your code outside of the lab. You should follow the install instructions on the git website. 

There are a few similarly-named tools that we'll be using and talking about in this tutorial, so you may find these definitions handy:
* **git** is the name of the version control tool itself. It's what provides you with the git commands we'll be using.
* **GitHub** is the name of the website that the COMP4034 tutorials are hosted on (this website!). It is a website that implements git protocols and provides repositories. We will use GitHub as a student-facing interface, however you will not store your code in private GitHub accounts. Instead you will use GitLab (see below).
* **GitLab** is the Computer Science internal git server. It's like GitHub, but private and accessible only to CS staff and students. You will be given a team space where you can create a repository for your code. 

# Cloning a git repository
**Before you start:** we will be using the Linux command line during this module. If you are not familiar with the command line, you can find resources at the bottom of this tutorial to help you - as you work through the tutorial, make sure to look up any commands you're not familiar with. 

The first step when working with git is often to use `git clone`. This creates a copy of a remote (on the Internet) repository on your local machine. Follow these steps to get a copy of the COMP4034 code onto your machine:
1. Open a terminal inside VSCode (View > Terminal) once your container is running.
2. You need to move into the directory where you want the code to go. This will be inside the `src` folder of your ROS2 workspace. In the terminal, type `cd ~/ros2_ws/src/` and press the Enter key
3. Now in the terminal, type `git clone https://github.com/RobotTeaching/COMP4034.git` and press Enter

Congratulations! You have successfully cloned the code from our GitHub onto your local machine. This is a good opportunity to practice your command line skills ;) try exploring your newly-downloaded repository using `cd` to change directories and `ls` to list directory contents. 

# Making a new repository in CS GitLab
**STOP!** Before you complete this section you will need access to [CS GitLab](https://projects.cs.nott.ac.uk)! You should sign-in to GitLab to activate your account. If you receive any kind of error message, fill in [this form](https://forms.cloud.microsoft/e/v5GzenC6T6). We will assign GitLab projects to teams before the Practical 1 deadline. Until then, just work on your personal account in the CS GitLab to complete this section.

1. The first thing you need to do is create a new project. From the left side panel choose "Projects", and then click the "New project" button in the top right corner of the screen. 
1. Select "Create blank project"
1. Name the project something sensible (like "COMP4034 git basics")
1. In the "group or namespace" drop-down, select your username 
1. Untick "Initialize repository with a README", leave the other settings as they are, and click "create project"

Move into that project. The project page will show instructions for pushing an existing folder to it. Let's explore what each of these commands do before we run them.

`cd existing_repo`: `cd` means "change directory", and you will need to replace "existing_repo" with the name of the repository you cloned previously.

`git remote add origin [url]`: registers the GitLab repository at that URL as a remote called origin. ("origin" is just the conventional name for your main remote location on the Internet.)

`git branch -M main`: git has a branching structure, which you can learn more about from the resources below. This command renames your current branch to main.

`git push -u origin main`: "git push" is the command used to move code from your local repository to your remote repository, and this command puts the code in the "main" branch. The `-u` flag links your local main to the remote one, so later you can just type `git push` and `git pull`.

## Using an access token as a password

We also need to set up an access token for security. Click your user icon (top right of the side panel) then click "Edit profile". This gives you a new side bar. Click "Access tokens" in that side bar, then "Add new token" in the top left. Your token needs a name and an expiry date (set it after the end of term, e.g. 31 January 2027), and you need to check the "read_repository" and "write_repository" scopes. Then click "create token". 

**Important: you will only be shown your access token once!** Keep it somewhere safe, e.g. in a password manager. You can issue a new token if you lose it, but you'll need to repeat the above steps. 

# Using our git repositories

**Note:** We will be maintaining 2 git repositories for this course. The first one you've already cloned, and that's where you will get code from our GitHub page (referred to here as "lab code"). The second will be the one you put your code into for pushing to GitLab (called "submission code". There is a workflow below in case you get confused. 

**Note:** If you run into permissions issues when trying to do this in Docker, make sure you are in the right folder. You can only `git init` inside the `src` folder.

1. The first thing to do is create a new folder inside `~/ros2_ws/src/` for your submission code
1. Copy the `practical_` folders from the lab code folder into your submission code folder
1. Open your submission code folder in the terminal (you can right-click in the window, then "Open in terminal")
1. Run the command `git init`. This creates a new git repository in your submission code folder
1. Run the command `git remote add origin https://projects.cs.nott.ac.uk/[your_repo].git` (copy it from the readme on GitLab to avoid mistakes)
1. Run `git branch -M main`
1. Run `git add -A`: this adds all new files in the git repo to the next commit
1. Run `git config user.name "Your Name"` and `git config user.email "you@example.com"` (git needs these to record who made each commit)
1. Run `git commit -m "First commit"` to add a commit message ("First commit" should be changed to a meaningful message) to the next commit
1. Run `git push -u origin main`
   - This will ask for your username, which is your IT username (the start of your university email)
   - The password is the access token we created earlier

You should get a message ending with "Branch 'main' set up to track remote branch 'main' from 'origin'" if your commit was successful; congratulations! 

# Git workflow

![Flowchart of the suggested git workflow](https://github.com/RobotTeaching/COMP4034/blob/main/images/git%20workflow.png)

# Useful links
[Download git and access git tutorials](https://git-scm.com/) 

[Git cheat sheet](https://education.github.com/git-cheat-sheet-education.pdf)

[Ubuntu terminal tutorial](https://help.ubuntu.com/community/UsingTheTerminal)

[Linux command line cheat sheet](https://phoenixnap.com/kb/wp-content/uploads/2023/11/linux-commands-cheat-sheet-pdf.pdf)