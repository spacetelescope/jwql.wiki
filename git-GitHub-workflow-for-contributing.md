The best method for contributing software to the `jwql` project is a workflow that involves forking the `jwql` repository, developing changes on branches, and opening pull requests through GitHub.  The workflow is outlined below:

1. Create a personal fork of the `jwql` repository by visiting the [`spacetelescope` repository](https://github.com/spacetelescope/jwql) and clicking the `Fork` button.

2. Make a local copy of your personal fork by cloning the repository (e.g. `git clone https://github.com/username/jwql.git`).

3. Ensure that the personal fork is pointing to the `upstream` `spacetelescope/jwql` repository with `git remote add upstream https://github.com/spacetelescope/jwql.git`

4. Create a branch on the cloned personal fork to develop software changes on:
    1. `git branch <branchname>`
    2. `git checkout <branchname>`
    3. Perform local software changes using the nominal `git add`/`git commit` cycle.

5. Push the branch to the GitHub repository for the personal fork:
    1. `git push origin <branchname>`

6. On the `spacetelescope` `jwql` GitHub repository, create a pull request with the base fork pointing to `spacetelescope:master` and the `head` fork pointing to the branch on your personal fork (i.e. `username:branchname`).  Note that if the branch is still under heavy development, you can put `WIP:` at the beginning of the pull request title to signify that the pull request is still a work in progress.  

7. Assign the pull request a reviewer, selecting a member of the `jwql` team.  They will review your pull request and either accept the request and merge, or ask for additional changes.

8. Iterate on additional changes if necessary.

9. Once the pull request has been accepted and merged, you can delete the local branch with `git branch -d <branchname>`.

10. You can keep a personal fork up-to-date with the `spacetelescope/jwql` fork by fetching and rebasing with the `upstream` remote:
    1. `git checkout master`
    2. `git fetch upstream master`
    3. `git rebase upstream/master`