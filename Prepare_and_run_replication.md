Prepare and run the replication
-------------------------------------

- You will need to [login to to CISER](https://ciser.cornell.edu/computing/computing-help/how-to-login/).
- Read the README that each replication archive should include. 
- Then Inspect the replication archive's programs. 
- Follow the instructions in either one of those. 

## Config file
It may be useful to  create a config file, for instance to define the basepath (see the [example in the template](https://github.com/AEADataEditor/replication-template/blob/master/template-config.do)):

-   create a configuration file with the following names

    -   Stata: `config.do`
    -   R:     `config.R`
    - Matlab:  `config.m`

-   Any base path should be added here, as a
    programming-language-specific macro variable:

```
  Stata: global basepath "/path/to/base/directory";
  R:     basepath <- file.path("path","to","base","directory")
  Matlab: (NEED EXAMPLE)
```
> For Stata, remember to use forward slashes ("/"), even on Windows. The R function [`file.path()`](https://stat.ethz.ch/R-manual/R-devel/library/base/html/file.path.html)  will do this automatically.

-   Check if the author's programs create a logfile. If not, add sample
    code to create such a logfile to the "config" file (the template
    config file already contains code for this):
  -  Stata:

```
        local pwd : pwd
        local c_date = c(current_date)\
        local cdate = subinstr("`c_date'", " ", "_", .)\
        log using "`pwd`/logfile_`cdate'.log", replace text
```
# The replication itself
- Continue to follow instructions in the README or the main program.
-   In the author's programs, as you work your way through, add lines
    that call the config file, and modify (global search-and-replace) any paths for files being
    read to where they can be found on your replication system, using
    BASEPATH as a replacement for the greatest part of the filepath.
- Example:
  -   Stata: The lines
```
      use "C:\Documents\Author\data\thisfile.dta"
```
becomes
```
      do "config.do"
      use "${basepath}/data/thisfile.dta"
```
  - R :
```
      source("config.R",echo=TRUE)
```
  - Matlab :
```
      NEED EXAMPLE
```
- Commit all the changes you made to make the code work:
Example of commands::
```
    git status
    git add *log
    git add programs/table1.do
    git add programs/figure10.do
    git commit -m "All the changes I made to make the code work on the system"
```
- Also: Important to keep note in [REPLICATION.md](https://github.com/AEADataEditor/replication-template/blob/master/REPLICATION.md) about whether you change
the directory, or any issue/progress you make on the replication.

# Once you are done
- Fill out the [exit questionnaire](https://github.com/labordynamicsinstitute/replicability-training/wiki/Questionnaires)
