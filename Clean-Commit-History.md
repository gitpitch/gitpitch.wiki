[[images/gp-banner.jpg]]

When developing GitPitch presentation content you will often need to commit and push changes so you can preview your presentation during development. The following approach is recommended if you are interested in keeping a clean git commit history in `master`.

Simply create a feature-branch and do all of your `busy` work in that branch. Then when you are happy with your final presentation `PITCHME.md` and associated assets, merge your feature-branch back into your master making sure to use a `squash` on the merge as follows:

```
git checkout -b presentation-dev-branch

#
# Now develop your presentation content in this branch,
# committing as often as you want
# Then when you are finished, do the following:
#

git checkout master
git merge --squash presentation-dev-branch

#
# Bundle all of your commit changes from your branch
# into a single commit on master ready for one final push
#

git add -A
git commit -m "Completed GitPitch presentation."
git push
```

This approach will keep your `master` commit history clean, you will end up with only a single commit comment in your master commit history for you presentation. And if you really want to you can always delete the feature branch you used for dev when you are satisfied you no longer need it.

Note, there are more advantages to simply keeping a clean `master` commit history when using feature branches. See the GiPitch [Caching Policy](GitPitch-Caching) for details.

An alternate approach that bypasses multiple-commits, based on using a `GitPitch Offline Bundle` is [described in detail here](Creating-Testing-Locally).