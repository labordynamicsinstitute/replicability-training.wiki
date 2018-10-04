Clone and populate the repository
---------------------------------

Proceed as follows:

-   Open a terminal at the repository location (varies by operating
     system)

-   Clone the repository as per the instructions on the Bitbucket page:

![](https://github.com/labordynamicsinstitute/replicability-training/blob/master/Fall2018/media/image6.jpg)

-   In words:
```
  git clone
https://fs379@bitbucket.org/aeaverification/aej-applied-10.1257-app.6.2.152.git
```
-   You will now have a directory called "aej-applied-...".

-   Download the template from [*this
   link*](https://github.com/AEADataEditor/replication-template/releases/latest/),
    and unpack it into the newly created directory (only keep the
    files, do not keep the directory called "replication-template").
- On Linux/Mac/Git bash:

```
  unzip -j *zip; rm *zip

```
-   Add the template files to your repository:

```
  git add *; git add .gitignore

```
-   Make sure you are in the correct directory before issuing the `git
   add` command (you should be in the “aej-applied…” directory)

-   If you type `git status`, your directory should now look like this:

![]( https://github.com/labordynamicsinstitute/replicability-training/blob/master/Fall2018/media/image2.png)

-   You should now commit this initial set of files:
```
  git commit -m "Importing the template"

```
  **EVERY COMMIT requires a COMMIT
     MESSAGE.**

- Now download the code and data archive, e.g., https://www.aeaweb.org/aej/app/data/0602/2012-0292_data.zip .

```
  wget https://www.aeaweb.org/aej/app/data/0602/2012-0292_data.zip

```
- Unzip it, maintaining the directory structure:
```
  unzip 2012-0292_data.zip
```

- Delete the ZIP file:
```
  rm 2012-0292_data.zip
```

-   You should now add and commit all program files, but ignore the data
   files!
```
   git add *do
   git add *pdf
   git status
   git commit -m 'Initial commit of article replication materials'
```

-   You are now set up to start assessing and replicating this article!
