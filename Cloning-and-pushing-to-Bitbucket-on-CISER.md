# Command line
Assuming you are setup on Bitbucket, drop to a command line (open Powershell) and type
```
git clone <URL>
```
replacing URL with a meaningful path to a Bitbucket repo, e.g.,
![command-line clone](https://github.com/labordynamicsinstitute/replicability-training/blob/master/images/bitbucket-1.PNG)

If private (should be the case for the repos in this project), you should then see the Git authentication window pop-up:
![command-line clone](https://github.com/labordynamicsinstitute/replicability-training/blob/master/images/bitbucket-2.PNG)

You can now modify the files. Once you are ready to add, commit and push,
```
git add .\README.md
git commit -m 'Minor modification'
git push
```
![command-line clone](https://github.com/labordynamicsinstitute/replicability-training/blob/master/images/bitbucket-3.PNG)

You should not be asked for a password in the same session.

![command-line clone](https://github.com/labordynamicsinstitute/replicability-training/blob/master/images/bitbucket-4.PNG)

# Sourcetree
Sourcetree is the free Bitbucket client for git. It is not installed on CISER.