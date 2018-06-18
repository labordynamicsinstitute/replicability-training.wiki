Tips and tricks for working with other people's Stata programs

## PERSONAL ADO DIRECTORY
**Issue:** When trying to install some extension Stata shows an error message such as: _file c:\ado\plus\next.trk already exists_

**Solution:** To the config.do (if using), add something like

[https://www.stata.com/support/faqs/programming/personal-ado-directory/](https://www.stata.com/support/faqs/programming/personal-ado-directory/)

sysdir set PERSONAL "/path/to/your/project/directory/ado/personal"
sysdir set PLUS "/path/to/your/project/directory/ado/plus"

where you would create a "ado" directory in the folder you are currently using for the replication (i.e., ..../10.1257/mac.12345/replication_xw435/ado).

Stata will then install the new extension into that directory instead of c:\ado\plus

## ADO FILES
If the programs include .ado files, these contain Stata commands that are presumably called from the main .do files.