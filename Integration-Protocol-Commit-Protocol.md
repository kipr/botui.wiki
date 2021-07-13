There isn't anyone that will strictly enforce this rule.
This is just a guideline, but it would be better to follow this procedure to keep everyone together.

### Pulling the latest software:
It is recommended that before you make any changes, you pull the latest version of the code.

Usually the best place to go will be: https://github.com/orgs/kipr/projects/3

This is where versions are managed and you can see which version is the one currently in development.

There should be a branch with that version title, for example "version26".
If there is no branch, then there has not been any additions past the latest version (master).

To get the new unstable version:
```shell
#Example using botui
git clone https://github.com/kipr/botui --branch version26
```
***
### Pushing Changes:
Once you have made your changes, and you feel they are high enough quality to add to the project, you need to push them to a branch and start a pull request. If you are not a member of the organization, you will need to do this with your fork of the repo and then do the pull request from your fork.

```shell
#initialize the local repository (usually not necessary but good to do)
git init

#Open a new local branch for your code, preferably named for what change is being made
git checkout -b johnDoeFixBug

#Add the files and create a commit
git add .
git commit -m "insert a message here about your changes"

#Push the commit to the server
git push origin johnDoeFixBug

#You will then be prompted to enter your email and password (or give a token)
```
