## Pathnames
Use **single** forward slashes everywhere ([source](http://www.dummies.com/programming/r/how-to-work-with-files-and-folders-in-r/)):

For a Windows path that would read `F:\\rschfs1x\userRS\F-J\XXXX_RS\Documents\Workspace\app.20160004`, use 

```r
lest<-read.dta("F:/rschfs1x/userRS/F-J/XXXX_RS/Documents/Workspace/app.20160004/ddd_long.dta")
``` 
## Package Dependency - if you want to use an earlier version of a package
The trick is to use the COPY of the CRAN repository at Microsoft, called the MRAN.

At the top of any R code - or, even better, at the top of the "config.R" - add the following lines:

```
mran.date <- "2019-09-01"
options(repos=paste0("https://cran.microsoft.com/snapshot/",mran.date,"/"))
```

You should use a judicious "`mran.date`", probably based on the date JUST prior to the release of the next version of R. You can look up those dates [here](https://cran.r-project.org/bin/windows/base/old/).

So for instance, if you want the last MRAN date prior to the release of R 4.0, you might choose "2020-03-15" (mid-March, prior to the release of R 4.0). At that time, the latest R version was R 3.6.3.

You should then be able to install packages in a version that is compatible with R 3.6.3 from the MRAN.

All package install functions in R should work "as-is", unless they explicitly download github versions or similar ("`remotes::install_github()`" or similar).

## Running R Scripts on CISER

Suppose that you would like to run a R script called "test.R" from the command line in CISER, and that you would like to create a log file, "test.txt", for your run. Then in your shell (e.g. Git Bash), enter the following:

```r
"C:\Program Files\R\R-4.2.0\bin\x64\R.exe" CMD BATCH "U:\AEAworkspace\test\test.R" "U:\AEAworkspace\test\test.txt"
```

Here, "`U:\AEAworkspace\test\test.R`" and `"U:\AEAworkspace\test\test.txt"` should be replaced with your file paths to "test.R" and "test.txt", respectively. (You can also rename "test.txt" as needed.)
