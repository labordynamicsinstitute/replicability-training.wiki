Prepare and run the replication
-------------------------------------

Note: don’t forget to create a `config.do` to create the basepath:

-   create a configuration file with the following names

    -   Stata: `config.do`

    -   R:     `config.R`

-   Any base path should be added here, as a
    programming-language-specific macro variable:

```
  Stata: global basepath "/path/to/base/directory";
  R:     basepath <- "/path/to/base/directory"
```

-   Check if the author's programs create a logfile. If not, add sample
    code to create such a logfile to the "config" file (the template
    config file already contains code for this):
  -  Stata:

```
        local c_date = c(current_date)\
        local cdate = subinstr("`c_date'", " ", "_", .)\
        log using "logfile_`cdate'.log", replace text
```
-   In the author's programs, as you work your way through, add lines
    that call the config file, and modify any paths for files being
    read to where they can be found on your replication system, using
    BASEPATH as a replacement for the greatest part of the filepath.
- Example:
  -   Stata:
```
      do "config.do"
      global myfile "\${basepath}/data/thisfile.csv"

```
- Commit all the changes you made to make the code work:
Example of commands::
```
    git status
    git add *log
    git commit -m "All the changes I made to make the code work on the system"
```
- Also: Important to keep note in REPLICATION.txt about whether you change
the directory, or any issue/progress you make on the replication.

- Fill out the exit questionnaire
