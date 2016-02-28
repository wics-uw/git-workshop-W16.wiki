Assuming you correctly set up your repositories (remote and local) you are now ready to try some feature development!

For this workshop, we're going to start with something simple, an event post. If you go to the [WiCS website](http://wics.uwaterloo.ca), you'll see that we make posts for all of our events. To try your hand at making changes
and committing to a git repository, you're going to write up a post for an event you would like to see WiCS run. This
can be _anything_ at _any place_ so feel free to get creative! And if it's something cool and viable, we might even end up running it. Take a little time to come up with some ideas, times and places for your event. Then go ahead with the following steps:

### Updating your Repository

Any time you start working on a new feature for a public git repository, you want to make sure that your local and remote forks of the repo are up to date with the public one. That way you are all synced up when you start making the changes. To do this, use the following commands:

`git checkout master         # Check out your master branch
git fetch upstream          # Fetch any new upstream code
git rebase upstream/master  # Rebase your master branch to match upstream
git push origin master      # Update your remote `origin` repository`

