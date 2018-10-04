Installing Git on your computer
-------------------------------

See https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

### Windows

-   You can obtain both a graphical interface and a command line interface by installing TortoiseGit ([*https://tortoisegit.org/*](https://tortoisegit.org/))

-   You can get a command line "terminal" by hitting the Windows key ![windows key](media/image5-small.png) and typing either "cmd" or "powershell". You can now use the same commands as on OSX and Linux.

-   If using CISER systems, you do not need to install git.

### Mac

-   To obtain a command line "terminal" on OSX, hit the "Command" key
    and "space", type "terminal" and hit enter.

-   you can install git on a Mac simply by trying to run *git* from the
   Terminal the very first time:

> git --version

-   If you don’t have it installed already, it will prompt you to
    install it from the Xcode Command Line tools

-   You can also install a more recent version from
     [*http://git-scm.com/download/mac*](http://git-scm.com/download/mac)

Learning the basics of Git
--------------------------

In general, we will provide you with the command line instructions for
git. Graphical interfaces may allow you to do the same thing, but the
command line instructions are identical across all platforms and
operating systems.

Follow the instructions at
[*https://git-scm.com/docs/gittutorial*](https://git-scm.com/docs/gittutorial).
For hands-on, make the following adaptations:

-   Instead of project.tar.gz use
   [*https://www.aeaweb.org/aej/app/data/0602/2012-0292\_data.zip*](https://www.aeaweb.org/aej/app/data/0602/2012-0292_data.zip)

-   Unzip it in a folder of your choice

-   Move into the unzipped folder using `cd path/to/folder` in your
     terminal window, where path/to/folder is the path to the folder

-   Put the folder under version control using `git init`
