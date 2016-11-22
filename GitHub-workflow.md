This is a detailed breakdown of the [GitHub Flow](https://guides.github.com/introduction/flow/) workflow for teams who are new to Git/GitHub

* open the terminal
* if you don't already have it, [clone the teamSKIM repository to your local machine](clone-the-GitHub-repository-to-your-local-machine)
* navigate in the terminal (using the `cd` command) into the teamSKIM directory 
* verify that your local machine does not have any local changed files:
  * `git status` should say:
      * "On branch master
      * Your branch is up-to-date with 'origin/master'.
      * nothing to commit, working tree clean"
* ensure that you have the latest changes from the GitHub repository:
  * `git pull --rebase`
* create a new branch for the bit of work you are about to do:
  * `git branch your-branch-name`
* switch to the new branch you have just created:
  * `git checkout your-branch-name`
* Now you can work away on your new branch, safe in the knowledge that it is nicely separated from the master branch
* Commit and push your work up to GitHub as often as you like ([regular commits are a good thing](https://sethrobertson.github.io/GitBestPractices/#commit)):
  * Commit locally:
    * `git status` will show which files have changed
    * (optional) `git diff your_file_name` to review your changes before committing them
    * `git add your_file_name` (do this for each file you want to commit)
    * `git commit -m "your succinct commit message"`
  * Push your commit up to GitHub:
    * `git push`
    * the first time that you `git push` you will receive an error saying that the current branch has no upstream branch.  This is expected - simply copy in the command at the foot of the error message: ` git push --set-upstream origin your-branch-name`
    * then `git push` will work fine for any subsequent pushes to the remote branch thereafter
* Nice work, you will now be able to see your branch on GitHub: https://github.com/MarkVee87/teamSKIM/branches
* When you are happy with your work on the branch and are happy for it to be reviewed by your team mates:
  * [Navigate to your branch on GitHub](https://github.com/MarkVee87/teamSKIM/branches)
  * Click on "*New pull request*" or "*Compare & pull request*" (they both do the same thing)
  * This will create a [pull request (a request for others to "pull" your code and review it)](https://help.github.com/articles/about-pull-requests/)
  * The team will be notified on Slack about the pull request
  * They can then [review](https://help.github.com/articles/about-pull-request-reviews/) it 
  * Once you have committed and pushed any changes that came out of the review(s) to the branch on GitHub, and the reviewer(s) have approved your pull request by giving it a :shipit: (`:shipit:`) squirrel, you can then [navigate in GitHub to the pull request](https://github.com/MarkVee87/teamSKIM/pulls), click on it and then click on "*Merge pull request*" - this will merge your work into the master branch.
  * Assuming there were no merge conflicts, you will see "*Pull request successfully merged and closed*", along with a message saying that your branch can now be safely deleted.
  * Go ahead and delete the branch by clicking on "*Delete branch*"
* Now, go back to the terminal on your local machine, and navigate to the teamSKIM folder once again
* Return to the master branch: `git checkout master`
* Pull down the latest changes from GitHub: `git pull --rebase`
* Delete your local branch now that you are finished with it: 
  * `git branch -d your-branch-name`
* Now you are ready to start your next bit of work - go back to the top of this guide, and repeat :-)

Some tips:

* `git status` and `git branch` are safe commands that you can run at any time to give you visibility about where you are and what state your files are in.

