## General Tips

* Remember to commit often, especially if you are stuck; if someone can download and run the code you are working with, it is much easier for them to spot and resolve the errors you're running into.

* If you are on a windows environment, in general make sure that your file paths use forward slashes (“/”), not back slashes (“\”). Windows will automatically give you paths that use back slashes, you must change them. Also, put quotes around your paths.

  
## FAQ's

**When I try to run a program, Stata/Matlab/etc. gives me an error that it cannot find “data.file”?**  
  
Make sure that “data.file” is in the same folder or directory as the program you are trying to run. Otherwise, you may need to use the following commands to point your software to the directory containing “data.file”. Note that "data.file" would be contained in the directory “file” in these examples:

Stata: cd “C:/local/directory/containing/data/file”  
Matlab:  
  
**I accidentally deleted a directory from the repository. What do I do?**  
  
1. Show the repo at the pre-deletion revision number (say, we deleted in revision 2, so look at revision 1)
2. Copy the deleted directory from previous revision (revision 1) into the current repository state
3. Verify the log message to ensure that the right directory was "restored"
4. Show the repo at its current state.  
  
The directory should be back. If not, talk to Flavio or Lars about it. If you make a bad change in the remote repository, it takes effect immediately. Fix it immediately as well.
  
## Stata

**I want to run my program in an older version of Stata?**  
  
Use the **version** command to emulate running the program on an older version. For example, to emulate Stata 12.1, use the following line:  
  
**version 12.1**  
  

## Matlab


(in progress)