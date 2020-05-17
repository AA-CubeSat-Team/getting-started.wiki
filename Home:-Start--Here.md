# Getting Started on Github
Github is a really powerful for developer teams. That being said it can be super frustrating and confusing the first time you learn it. One of the things that really helped me as a programmer was having a cheat sheet available for certain commonplace workflows.

The basic idea of Github (and git) is that the files in a repository are stored "globally" on something other than your machine -- this is sometimes called the "remote" copy. All collaborators can see and access the remote copies. When you clone a repository, you make a "local" copy that exists only on your machine. Only you can see and edit these files for now. Once you've made changes that you're happy with, you can push these changes from your local copy to the remote copy so that all of your collaborators can see them!

This tutorial will go through the basic commands and workflow for how to use Github with the AACT. It's not meant as an exhaustive introduction to git or Github because there are many (much better) resources for that online. The purpose of this Wiki is to standardize the use of Github within AACT projects so that everyone is using roughly the same workflow when it comes to developing software (or any other git-managed) tools for our CubeSat missions.

## Organization of the Tutorial
The best way to interact with git is to use your computer's terminal. If you aren't familiar with it, it may seem opaque at first, but it won't take long to get used to the basic commands, and you'll quickly become confident. A basic how-to on using the terminal can be found [here](https://github.com/AA-CubeSat-Team/getting-started/wiki/Terminal-Tutorial).

Text that looks like `$ this` is used to convey a command that you would enter in the terminal. The $ symbol is not part of the command; it just a convenient way of indicating that this is a terminal command and not something else (the terminal prompt usually has this same symbol). 

## Downloading Git
You may not have git installed on your machine by default. To download it, the [instructions here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) are recommended.

Once you've downloaded it, it is good practice to set up your local environment (also called your config) to contain some personalized info. You'll only have to do this once, and instructions can be found [here](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup). 
