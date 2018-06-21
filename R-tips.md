## Pathnames
Use **single** forward slashes everywhere ([source](http://www.dummies.com/programming/r/how-to-work-with-files-and-folders-in-r/)):

For a Windows path that would read `F:\\rschfs1x\userRS\F-J\XXXX_RS\Documents\Workspace\app.20160004`, use 

```r
lest<-read.dta("F:/rschfs1x/userRS/F-J/XXXX_RS/Documents/Workspace/app.20160004/ddd_long.dta")
``` 

