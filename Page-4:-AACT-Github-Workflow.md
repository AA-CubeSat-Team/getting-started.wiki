The general AACT workflow is summarized in the figure below. 
![](https://github.com/AA-CubeSat-Team/getting-started/blob/master/wiki_figures/git_workflow.png)

The basic steps are listed out below

1. Clone or pull a copy of the repository's default branch, this is usually called `develop`
2. Create a local branch using the nomenclature `develop_yourname`
3. Create and edit files as needed using whatever method is appropriate. When you're done, commit your changes with a helpful commit message.
4. Push your changes to a remote copy of your branch (it should have the same name and be visible on the repository's github webpage).
5. Open a pull request to merge your branch's changes into develop, be sure to clearly write out what changes you've made, where any unit tests are, and select someone from your subsystem as a reviewer.
6. **At major milestones only**, someone (usually the subsystem lead) will merge the current `develop` branch into the `master` branch and tag the release according to the milestone at hand (e.g., flatsat, engineering unit, flight unit, etc.).

## Typical Workflow
Typically, you will only need to clone a repository once. It is good practice to update your local copies frequently using `$ git pull` though, especially when others are making frequent updates to the remote repositories. 

Most of your development cycle will be spent in steps 2-4, and periodically step 5 when you have completely finished a feature and are ready to have someone review it. "Completely finished" here means that you have designed it to have all of the functionality that your AACT teammates are expecting, and have unit tested each of these capabilities in a way that is easily reproduced by someone on your subsystem. 