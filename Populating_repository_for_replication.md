Clone and populate the repository
---------------------------------
> Note: the images below refer to a particular example. Your precise parameters will be different. For instance, `fs379` will be replaced with your own netid or Bitbucket login.

Proceed as follows:

-   Click on the `Clone` button on the Bitbucket repository page, which will provide you with  instructions:

![](https://github.com/labordynamicsinstitute/replicability-training/blob/master/Fall2018/media/image6.jpg)

- Open a terminal at the repository location (varies by operating
     system)

-   In words:
```
  git clone
https://(netid)@bitbucket.org/aeaverification/aej-applied-10.1257-app.6.2.152.git
```
-   You will now have a directory called "aej-applied-...". You should "enter" it (e.g., `cd aej-applied-...`)

> Ignore the message "You appear to have cloned an empty repository." This is normal.

-   Download the template from [*this
   link*](https://github.com/AEADataEditor/replication-template/releases/latest/),
    and unpack it into the newly created directory (only keep the
    files, do not keep the directory called "replication-template").
- On Linux/Mac/Git bash:

```
  unzip -j *zip; rm *zip

```
:warning: Delete any files from the template that you do not need, including the README.md file.
> For instance, the template contains a `template_config.R` for articles that use R. If your article does not use R, delete it.

:warning: Rename any files
> For instance, the template contains a `template_config.do`, which you should rename to `config.do` if you intend to use it.

-   Add the **relevant** template files (and only those) to your repository:

```
  git add config.do
  git add REPLICATION.md
  git add .gitignore

```
-   Make sure you are in the correct directory before issuing the `git
   add` command (you should be in the “aej-applied…” directory)

-   If you type `git status`, your directory should now look like this:

```
Changes to be committed:
  (use "git rm --cached <file>..." to unstage)

      new file:   .gitignore
      new file:   REPLICATION.md
      new file:   config.do
```
-   You should now commit this initial set of files:
```
  git commit -m "Importing the template"
```
:rotating_light: **EVERY COMMIT requires a COMMIT
     MESSAGE.**

- Now download the code and data archive, e.g., [*https://www.aeaweb.org/articles/attachments?retrieve=femSIQOVNV_qoIaa_KFuGWz1VIdU0xVS*](https://www.aeaweb.org/articles/attachments?retrieve=femSIQOVNV_qoIaa_KFuGWz1VIdU0xVS) (from https://doi.org/10.1257/mac.20150153) .

```
  wget "https://www.aeaweb.org/articles/attachments?retrieve=femSIQOVNV_qoIaa_KFuGWz1VIdU0xVS" -O "replication.zip"

```
- Unzip it, maintaining the directory structure:
```
  unzip replication.zip
```

- Delete the ZIP file:
```
  rm replication.zip
```
- Edit `SRC.txt` and add the link you used to download the replication package
-   You should now add and commit all program files, but ignore the data
   files! For instance, 
```
   git add *do
   git add *pdf
   git status
   git commit -m 'Initial commit of article replication materials'
```

:arrow_forward: You are now set up to [start assessing and replicating this article](Prepare_and_run_replication)!
