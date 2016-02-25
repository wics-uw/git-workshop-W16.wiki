### Forking and Cloning a Repo

Now that you have git installed and setup on your computer, you are each going to fork a copy of this repository, and clone a local copy of it to your machine. If any of those words are confusing, try reading the [Words to Know](https://github.com/fboxwala/git-workshop-W16/wiki/Words-to-Know).

Make sure you are logged in to github and click the `fork` button in the right hand corner of this page. Once the cute little animation is done, you will own a personal copy of this repository in your github account. You can do whatever you want to that repository and it will have no affect on this one until you submit and get merged a pull request. Poke around the various files you just forked to get used to the GUI on github.

Now you want to clone _your fork_ of the repository to your machine, so that you can work on the code.

Open a terminal (the git bash utility on Windows) and navigate to a directory where you would like to put a copy of this repository. If you have never used a terminal before, you will find [this unix 101 tutorial](http://accc.uic.edu/service/shell-accounts/basic-unix) helpful. 

For example to navigate to "Documents" type:

`cd Documents`

Now to clone your repository:

`git clone http://github.com/username/git-workshop-W16.git`

Where `username` will be replaced with your username. You can also copy this url on the top right of your repos page, next to the button that says `HTTPS`.

Now if you run `ls` in your directory, you will see all the files and folders located in it, including the one you just cloned, called website. `cd website` to get into it.

Now you have to tell git your name and email, so it knows who is making contributions.

`git config user.name "Your name"`

`git config user.email "you@you.com`
