Git is a version control system for software development. GitHub is a website for sharing and making public projects that use git. Other such websites include [BitBucket](https://bitbucket.org/) and [GitLab](http://git.uwaterloo.ca).  

Basically, git and GitHub makes it easy for many people to contribute to a coding project (or other project).  

To explain with an example, the [source code](https://github.com/wics-uw/website) for the [WiCS website](http://wics.uwaterloo.ca) is a public git repository. The repository contains all of the code and content we've written for the website, and all the history of every change we've ever made to it. The repository you are in right now is just a copy of the code there - minus the history of changes. We'll refer to the WiCS website as an example 
for the rest of the workshop.

### Committing and the Commit History
Committing is how you make changes to content in a git repo, and every change is saved in the commit history. Having this is super useful because:   

- It gives you the ability to return to the state of your repository before a specific commit
- It shows you which commits break which things
- It shows you how the repo evolved with each change

You can poke around the commit history of this repo, by going to code tab > commits, or the much more [interesting commit history] (https://github.com/wics-uw/website/commits/master) of the WiCS website repository.

The actual internals of how git handles this are more complicated than the scope of this workshop. However, you can
learn more about it [here](https://medium.com/@pierreda/understanding-git-for-real-by-exploring-the-git-directory-1e079c15b807#.cdi17fu8p) and also other places on the internet.

### Branches
You will notice when you navigate to the code tab for any repository, you can view the branches for that repository. Our repo has 1 branch: **master**. Every git repository comes with a master branch, you can think of this as the "main" branch of your repo. 

When you make a "branch off of main" 

