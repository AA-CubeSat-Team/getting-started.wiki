# Getting Started on Github
Github is a really powerful for developer teams. That being said it can be super frustrating and confusing the first time you learn it. One of the things that really helped me as a programmer was having a cheat sheet available for certain commonplace workflows.

The basic idea of Github (and git) is that the files in a repository are stored "globally" on something other than your machine -- this is sometimes called the "remote" copy. All collaborators can see and access the remote copies. When you clone a repository, you make a "local" copy that exists only on your machine. Only you can see and edit these files for now. Once you've made changes that you're happy with, you can push these changes from your local copy to the remote copy so that all of your collaborators can see them!

This tutorial will go through the basic commands and workflow for how to use Github with the AACT. 

## Organization of the Tutorial
The best way to interact with git is to use your computer's terminal. If you aren't familiar with it, it may seem opaque at first, but it won't take long to get used to the basic commands, and you'll quickly become confident. A basic how-to on using the terminal can be found [here](https://github.com/AA-CubeSat-Team/getting-started/wiki/Terminal-Tutorial).

Text that looks like `$ this` is used to convey a command that you would enter in the terminal. The $ symbol is not part of the command; it just a convenient way of indicating that this is a terminal command and not something else (the terminal prompt usually has this same symbol). 

## Cloning
Cloning is the process of copying an entire repository (project) or part of one to your local computer
1. Cloning a Repository:
   * `$ git clone https://github.com/AA-CubeSat-Team/repositoryname/`

## Branches (light)
Branches are a way to make a working copy and backup copy of your project. Anytime you are adding to something it is best to make your own branch (copy of the project) and work on that. We will go in depth on branching later.
1. To make a branch (and move to it):
   * `$ git checkout -b branchname`
2. To just move to a branch:
   * `$ git checkout branchname`

## Pushing
Once you have started a project and made changes locally you will need to send those changes up to github.com. This process is called pushing. The work flow looks like this:

1. `$ git status` will tell you what is going on with your repository. (is it up to date? etc)
2. `$ git add .` will add any untracked files. (basically informing git which files belong to this project
3. `$ git commit -am "your message"` tells github what you are about to send up to the cloud and how much space to make
4. `$ git push` uploads the files to github

**WARNING: YOU MAY HAVE TO PUT SUDO IN FRONT OF ALL OF THESE COMMANDS (it will ask you for your computer pswd)**

## Pulling
If somebody has made changes to a repository, or more specifically a branch of that repository. They don't automatically show up on your machine. In order to see the changes locally that someone has pushed to the online repository you have to pull them onto your machine. This one is straight forward:

1. `$ git status` shows how far behind you are and if there are conflicts
2. `$ git pull` pull changes 

