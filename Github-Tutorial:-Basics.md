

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

