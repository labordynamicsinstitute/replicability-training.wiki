Tips and tricks for working with other people's Stata programs

## PERSONAL ADO DIRECTORY
### Ado files not found
**Issue:** When an error message such as `xml_tab command not recognized` or `outreg2 command not recognized` appears...

**Solution** it usually means that you need to first install the command before running the .do file. Try

```
ssc install outreg2
```
or possibly 
```
search this_great_command
```
followed by
```
net install  this_great_command, from(https://this_great_command.com/stata)
```
Please be sure to make a note of this installation in the Replication.txt!!

**Issue:** When trying to install some extension Stata shows an error message such as: `_file c:\ado\plus\next.trk already exists_`


**Solution:** To the `config.do` (if using), add something like


```
sysdir set PERSONAL "/path/to/your/project/directory/ado/personal"
sysdir set PLUS "/path/to/your/project/directory/ado/plus"
```
where you would create a "ado" directory in the folder you are currently using for the replication (i.e., ..../10.1257/mac.12345/replication_netid/ado).

Stata will then install the new extension into that directory instead of c:\ado\plus ([source](https://www.stata.com/support/faqs/programming/personal-ado-directory/) )

### I want to run my program in an older version of Stata?
  
Use the [version](https://www.stata.com/manuals/pversion.pdf) command to emulate running the program on an older version. For example, to emulate Stata 12.1, use the following line:  
```  
version 12.1 
```  
This fix may be relevant when running into problems with the tobit regression. 

## ADO FILES
If the programs include .ado files, these contain Stata commands that are presumably called from the main .do files.

## MAIN DO FILE
### Log files:

* Always create log files for the main **.do** files (unless the **.do** files already contain code creating them). Oftentimes authors will not create separate output files for the results so you’ll be required to scroll through the log file to find them. Log files are also useful for debugging when the code is very long and doesn’t fit into the Stata results window.

* The code for creating log files can be found in the [template-config file](https://github.com/AEADataEditor/replication-template/blob/master/template-config.do). If you need to create more than one log file make sure that you change the name first (adjust `"logfile_`cdate'.log"`).

### Running other do files
Some code has a main "`replication.do`" or "`main.do`" etc., which will have lines such as

```
do tables.do
```

This is a problem, because any parameters from main.do, such as changing where you install Stata packages (`sysdir PERSONAL "/path/to/somewhere"`) are lost...

Replace the above with

```
include "tables.do"
```
and you will be fine.

The difference is that the first one executes the `tables.do` in a somewhat fresh environment. The second one simply includes the code (as if copying-and-pasting) in the `main.do`, by reference, and thus inherits everything that is transient (such as tempfiles, etc.)

This may not always work - sometimes authors rely on that reset that happens when you use the `do tables.do` version. 

Always use `include config.do` for `config.do` files however. 