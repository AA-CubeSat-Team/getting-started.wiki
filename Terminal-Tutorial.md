# Getting Started with Terminal
Terminal is a super efficient way to navigate your computer. And while it may seem cumbersome at first, it is actually really awesome for navigating files and projects! It just takes some time to get used to it...painful time. BUT hopefully these few commands and workflow examples will help you get up and running.

Whenever we talk about directories we mean folders. In most CS-talk you hear 'folders' referred to as directories because that is what the computer calls them. In addition to this, everything after the `$ ` is what you type into your terminal (or console). Last but not least everything with '%' before it is a comment, don't type it in.

## Useful Commands
* `$ ls` lists all files and sub-directories contained in the current directory (if you're ever lost type this in)
* `$ cd foldername` will allow you to move (or change directory) into the sub-directory called "foldername" so long as it resides in your current directory (that is, you should see it when you type in `$ ls`)
  * use `$ cd ../` to navigate **up** one level
  * use `$ cd` to move back to your home directory (from anywhere)
* `$ mkdir foldername` makes a new folder called "foldername" in your current directory
* `$ rm -rf foldername` will forcibly delete the folder named "foldername" 
* `$ open foldername` will open the folder "foldername" in the file browser (on Mac this is Finder)
  * `$ open .` will open whatever folder you are currently in, in the file browser
  * `$ open filename.ext` will open the file "filename.ext" in whatever **default** program open files of the type .ext

## What You Need to Use Github in the Terminal
You really only need to know the basics to use Github in the terminal. Usually, just being comfortable with commands above is enough. 

When you open a fresh terminal, the default starting directory is your **home** directory. This usually has the same name as whatever login name you use (for me it's the directory `Macintosh HD/Users/Taylor`). Sometimes, you'll see it represented simply by the shorthand `~`. 

Using `cd` to navigate to the directory where your Github files are located, you can use the `open .` command to then open the Github folders in the file browser, edit them normally, and then return to the terminal to commit/push your changes (more on that later). At a basic level, all you need to do in the terminal is navigate and open your file browser. 