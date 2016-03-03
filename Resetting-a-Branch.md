If you've found yourself on this page, someone has probably asked you to reset your branch. 

What this means is that you need to roll back on the commits you've made recently, because something you changed was not mergeable, and the fastest way to fix that is to delete the change and start over.

First, run: 

`git log --format=oneline`

Find the first six characters in the hex code for the commit you want to roll back to, then hit q to exit the log.

To roll back the commits do something like:

`git reset --hard 63ab2o^`

This will delete all the commits up until and including the commit with hex 63ab2o.

Now run:

`git push --force origin HEAD`

To update your remote repository. 