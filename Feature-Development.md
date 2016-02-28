Assuming you correctly set up your repositories (remote and local) you are now ready to try some feature development!

For this workshop, we're going to start with something simple, an event post. If you go to the [WiCS website](http://wics.uwaterloo.ca), you'll see that we make posts for all of our events. To try your hand at making changes
and committing to a git repository, you're going to write up a post for an event you would like to see WiCS run. This
can be _anything_ at _any place_ so feel free to get creative! And if it's something cool and viable, we might even end up running it. Take a little time to come up with some ideas, times and places for your event. Then go ahead with the following steps:

### Updating your Repository

Any time you start working on a new feature for a public git repository, you want to makehttps://github.com/fboxwala/git-workshop-W16/wiki/Pull-Requests sure that your local and remote forks of the repo are up to date with the public one. That way you are all synced up when you start making the changes. To do this, use the following commands:

`git checkout master         # Check out your master branch`
`git fetch upstream          # Fetch any new upstream code`
`git rebase upstream/master  # Rebase your master branch to match upstream`
`git push origin master      # Update your remote `origin` repository`

### Making a New Branch

Like I mentioned in the Intro to Git page, it's good practice to make a new branch before starting on a new feature. 
To do this just run the following command:

`git checkout -b "name-of-feature"`

This will create a new branch called "name-of-feature" and will switch to using that branch as where you're working 
right now. In this case, you can just put the name of your event as the branch name.

### Writing up an Event Post

A great thing about working on an open source git repository, is that you have access to all the code written by anyone else in that repo. This is super helpful for when you need to learn about the conventions used in that repository during feature development.  

For example, on the WiCS website, all of our event posts follow a very specific naming convention and outline, and they are all written in Markdown, a markup language for HTML. While writing your event post, you may find this [markdown cheat sheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) useful. To learn how to format your event post, find one of the past posts and review it. (Hint: try `cd content/W2016`)

Once you are sure of having the correct naming and formatting conventions, you can go ahead and create the file:

`touch "name-of-file"`

Open the file you just created in your text editor and write up your post!

### Adding and Committing your Changes

Once you are happy with your file, you can add and commit your changes to the repository.

`git add filename`

Always add one file that you've changed at a time. Doing things like `git add *` can end up including some messy files you don't want.

`git commit -m "A commit message"`

There are some conventions we follow for commit messages. Here is some great advice from Elana Hashman about it:

+ Use present-tense, imperative commit messages.
  + **DON'T** write "This fixes issue #234 by optimizing the algorithm"
  + **DO** write "Optimizes algorithm; fixes #234"
+ Write descriptive commit messages that give the reviewer the big picture
  + **DON'T** write "Updates in css files"; this is redundant and can be
    determined by viewing the files the patch modifies
  + **DO** feel free to write multi-line commit messages; keep in mind that
    while only the first line is visible in summary view, additional comments
    below go into the git log and can be very useful
+ Separate commits in the smallest logical, reversible steps possible.
  + **DON'T** submit multiple small commits fixing typos; rebase these into a
    single commit
  + **DO** include whitespace updates in a separate commit from code changes,
    template changes separate from adding content, etc.
+ Ask for help if you're not sure how to do some of these things!

Now just update your forks remote repo with the changes you just committed:

`git push origin HEAD`

Once you've done all these steps you're ready to submit a [Pull Request](https://github.com/fboxwala/git-workshop-W16/wiki/Pull-Requests)