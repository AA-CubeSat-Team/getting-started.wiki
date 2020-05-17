This part will take you through the basic steps of _cloning_ a repository; also known as making a local copy that you can edit without affecting the "global" remote copy that everyone can see. After providing some basic commands for how to clone a repository, we'll go through the basic workflow steps that all members of AACT should be using.

>We will use the **soci_eps** repository as an example on this whole page, and assume that you are interacting with Github through the terminal.

Before you clone, open a terminal and set your current directory to your home directory using the `cd` command (typically this can be done with `cd ~`). Type `$ mkdir AACT` to create a new folder called "AACT". We recommend that you clone all new AACT repositories inside this folder -- that way you won't clutter up your home directory, and all repositories for your work with AACT are in the same place. Once you've created the folder, type `$ cd AACT/` to change your current directory to this newly created one. Now you're ready to clone a repository.

# Cloning
Cloning is the process of copying an entire repository to your local computer. The files will be placed in a folder called "soci_eps" that resides in the AACT folder. Make sure you followed the steps above to create and set your current directory to be the AACT folder.  
1. To clone a copy of all files on the default remote branch:
  * `$ git clone https://github.com/AA-CubeSat-Team/soci_eps/`
2. If you want the files to be stored in a folder that is named something other than the repositories name (not recommended, but sometimes useful):
  * `$ git clone https://github.com/AA-CubeSat-Team/soci_eps/ new_folder_name`
3. _I cloned, but there are some files missing -- where are they?_ If your project has _submodules_, then you will need to add a special command to clone these too. A submodule is a second Github repository that is included in order to use files from that repository. The "soci_eps" repository uses the "soci-gnc" repository as a submodule so that it can easily update to new GNC files as they are made without having to manually copy/paste anything over.
  * `$ git clone --recurse-submodules https://github.com/AA-CubeSat-Team/soci_eps/` 

Note that simply cloning will provide you with a copy of the repository's default branch. Before you change any files, it is best practice to create your own branch. This ensures that you always have a clean (unchanged) copy of the remote files on your local machine in case you need them (and eventually, you will).

# Branches
Branches are a way to make a working copy and backup copy of your project. To "make a branch" is to make an entire copy of all files in a repository. Several branches can exist at once, each with different versions of the same file, but only one can be "checked out" and available to you at any given time. AACT practice is to create your own branch anytime you are editing files.   
1. To create a branch called "branch_name", which will **not** check it out and set it as the current working branch:
  * `$ git branch branch_name`
2. To create a branch called "branch_name" **and** set it as the current working branch:
   * `$ git checkout -b branch_name`
3. To switch to an existing branch called "branch_name"
   * `$ git checkout branch_name`
4. To delete the branch called "branch_name":
  * `$ git branch -d branch_name

> AACT practice is to name your branches with your name in it. For example, if I make a branch to copy the `develop` branch, I would call it `develop_taylor`. This lets us easily keep track of who created (and is likely working on) that particular branch

## Master and Develop Branches
By default, Github creates a single "master" branch when a new repository is created. AACT practice is to use this Master branch for flight-ready code, or any major code releases (like for flatsat, engineering units, etc.). A "develop" branch should be created **at the remote level** and set to the default branch to facilitate the day-to-day stuff. 

To do this on github, you can create a new branch called develop from the front web page. For our example, this is `https://github.com/AA-CubeSat-Team/soci_eps`. On the front page, click the "Branch" drop down menu and create a new branch called "develop". See the figure below.
![](https://github.com/AA-CubeSat-Team/getting-started/blob/master/wiki_figures/develop_branch.png)

To set your default branch to be develop, go to `Settings->Branches` and edit the Default Branch to be the newly created "develop" branch. See the figure below
![](https://github.com/AA-CubeSat-Team/getting-started/blob/master/wiki_figures/default_branch.png)

# Commiting Your Changes
Once you have cloned a repository, made a new branch in your name, and made changes to some files locally, you will need to "commit" those changes in order to save them. Even when you commit, others cannot yet see your changes. The commit work flow looks like this:

1. `$ git status` will tell you what files you have changed
2. `$ git add file_name` will add any untracked files, informing git which files you care to permanently save
  * to add **all** files at once, you can use `$ git add --all`
3. `$ git commit -am "your message"` will commit your changes to the current branch. This adds a record of all the changes you "added" to the commit during the previous step, including a line-by-line record of what code was changed (from what to what). It adds a unique identifier called a commit hash to this exact set of changes.

> The commit message should be a useful description of what changes were made as part of this commit. Try to summarize everything in 1-2 sentences; what feature were you working, what files did you change? Picture yourself searching back through your commit messages 3 months from now looking for when something specific happen (when did I create that unit test?) -- help yourself out by being specific & covering everything.

> AACT best practice is to commit small but meaningful changes to the code at one time. We try to avoid committing half-finished code. If you finish the creation of, testing of, or debugging of a specific piece of software, go ahead and commit that. If you started working on something but only got partway through, leave the commit for later -- the file will still be saved locally. Of course, use your common sense: if you wrote 1000 lines of code and still need to write 1000 more to finish a function, commit/push that to minimize the risk of losing it. If you wrote 10 and have 10 more to go, just hold your horses.

# Pushing
Pushing your code means to update the "global" copy of the repository's files with your recently committed files. You need to push your code to allow others to see it, and to store a copy of your work in the cloud. To help organize things, it's best practice to create & push to a _remote_ version of your local branch (that has the same name).

1. To create a remote version of a local branch use:
  * `$ git push -u <remote_branch_name> <local_branch_name>`
  * try to keep <remote_branch_name> = <local_branch_name>
2. The `-u` flag ensures that your `<local_branch_name>` tracks the `<remote_branch_name>`, you only need to do this once
3. To push your changes **after** the setting the upstream branch the first time, use:
  * `$ git push <local_branch_name>`

> AACT practice is to **never** push code directly to a repositories "master" or "develop" branches -- those will be reserved for flight-ready code and/or code that has been reviewed by other members of the team.

# Pulling
If somebody has made changes to a repository, or more specifically to a branch of that repository, they don't automatically show up on your machine. In order to see the changes locally that someone has pushed to the remote repository, you have to "pull" them onto your machine. This is fairly straightforward:

1. `$ git status` shows how far behind you are (it will print the # of commits that you are behind on your current branch)
2. `$ git pull` pulls the changes from the remote copy into your local copy

# Pull Requests
This is the final step in the process to get your software merged into either the "develop" or "master" branch. This should only be done when a **feature is fully complete, unit tested, and/or debugged as best as possible**. Please try to avoid opening pull requests for software that we know is either incomplete or contains bugs. 

Once you've committed and pushed some changes to a remote copy of your working branch, go to the repository's webpage on Github to open a pull request. Click on the "Pull requests" tab, and then "New pull request". Choose the target branch (usually "develop") and the to-be-merged branch (your working branch) See the figure below.
![](https://github.com/AA-CubeSat-Team/getting-started/blob/master/wiki_figures/pull_requests.png)

Make sure to clearly describe the features that you are asking to be merged. If applicable, also indicate where someone can find a unit test of the software you're adding as part of this pull request. Don't be afraid to make a list and be descriptive. Lastly, tag someone from your subsystem as a reviewer -- they will pull your files, run your tests, read your code, or do whatever review is appropriate, prior to approving your pull request. See the figure below for an example of what a pull request looks like _before_ it is merged. 

>It is important that someone else looks over your code before it gets merged, this helps us catch bugs as early as possible, and you'll find is a standard industry practice, so get used to it!

![](https://github.com/AA-CubeSat-Team/getting-started/blob/master/wiki_figures/pull_request_example.png)


