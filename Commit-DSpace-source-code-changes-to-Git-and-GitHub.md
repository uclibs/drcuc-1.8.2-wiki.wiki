DSpace source code on the production and test servers can be found at /usr/local/src/dspace/drcuc-1.8.2.

1. Change to DSpace user `sudo su - dspace`
1. Change to the DSpace source directory `/usr/local/src/dspace/drcuc-1.8.2`
1. Verify you are on the proper Git branch `git branch`
1. Verify the branch is clean to start with `git status`
1. Copy the changes into the source directory by running `/usr/local/src/dspace/drcuc-1.8.2/sync.sh`
1. View the changes `git status`
1. Commit changes to Git.

The repository should also be pushed to the **private** remote on UC's Github at https://github.uc.edu/uclibs/drcuc-1.8.2.  Pushing to GitHub requires setting up ssh keys in your account.  You will only be able to push to GitHub while in your own account.  **Don't push while you are the dspace user.**
`git push origin test-server` or `git push origin production`