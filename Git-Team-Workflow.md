Getting the code
----------------

[Visual Git Reference](http://marklodato.github.io/visual-git-guide/index-en.html)

 - Fork the `kairos-automotive/carla-brain` repository to your own account using the fork button on the top-right of the GitHub page.
 - Clone your repository, ie.:
   - If you use ssh: `git clone git@github.com:username/carla-brain.git`
   - If you use https: `git clone https://github.com/username/carla-brain.git`
 - Make sure to move inside the directory ie.: `cd carla-brain`
 - Add upstream, ie.:
   - If you use ssh: `git remote add upstream git@github.com:kairos-automotive/carla-brain.git`
   - If you use https: `git remote add upstream https://github.com/kairos-automotive/carla-brain.git`

Working on the code
-------------------

 - Go to the master branch of your cloned repository: `git checkout master`
 - Create a branch: `git branch my-work`
 - Check out the branch: `git checkout my-work`
 - Do your work and commit it to the branch
 - Make smaller commits rather than larger and don't commit in one commit things that are not logically connected. Check out [good guide to commit messages](https://robots.thoughtbot.com/5-useful-tips-for-a-better-commit-message). Also consider sqashing your commits as [described here](https://robots.thoughtbot.com/autosquashing-git-commits)
 - You can push your work to GitHub as often as you like: `git push origin my-work`


Creating a pull request
-----------------------

 - Make sure that you committed all the work to your `my-work` branch
 - Update your branch from upstream one last time
 - Ensure that 
   - it compiles with `catkin_make`, (make sure you're inside of `ros` subdirectory and `source`d `devel/setup.bash`)
   - pylint passes: `./run-pylint.sh` in the top directory. Run `./run-pylint.sh <pathspec>` with a git commit id to also check already committed changes. Example: `./run-pylint.sh upstream/master`. Consider the 10.0 as ideal goal to reach for all files.
   - The unit tests are passing with `source devel/setup.bash && catkin_make run_tests`  
 - Push all the patches to GitHub: `git push origin my-work`
 - Create a pull request against `kairos-automotive/carla-brain` using the web interface in your account (not the kairos's - that will make a request against Udacity).
 - IF you have forgotten to get all the latest changes from upstream before pushing to your remote branch then you would see a message on github in the pull request about 'This branch is out-of-date with the base branch'. To fix, follow instructions on rebasing your local branch (below.) Then you have to force push to your remote branch ([Blog Link](https://blog.sensible.io/2012/10/09/git-to-force-put-or-not-to-force-push.html)): `git push origin my-work --force`
 - Wait for the request to be reviewed
 - If changes are requested, make the changes, commit them to your `my-work` branch, and push the new commits to GitHub: `git push origin my-work`
 - Repeat until the request is merged (person merging should choose 'Rebase and Merge')
 - Delete the branch when merged `git branch -D my-work`

Updating your repository with upstream changes
---------------------------------------------

If somebody else's (or yours) changes were merged to the main repo and you want your local repo to reflect them, do:

 - Fetch the changes from upstream: `git fetch upstream`
 - Go to your local master branch: `git checkout master`
 - Rebase it: `git rebase upstream/master`
 - Push your local master to your GitHub: `git push origin master`

Please avoid doing `git pull`, having fetch & rebase workflow results in a more readable history. Read this on rebase vs merge to understand this part of workflow better: https://www.atlassian.com/git/tutorials/merging-vs-rebasing

You should also update your current work branch too to avoid merge conflicts in your future pull request:

 - Checkout the branch: `git checkout my-work`
 - Rebase against your master: `git rebase master`
 - Work as before