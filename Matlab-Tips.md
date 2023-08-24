Tips and tricks for working with other people's Matlab programs  

## Adjusting paths globally in a Matlab program

Many authors don't do this, but when you replace hard-coded filepaths in Matlab, please do the following:

Say the author has code like

```
xlsread('C:\Users\me\submission\AEJMacro\yesterday\data.xlsx')
```

You should do the following:

- Copy [`template-config.m`](https://raw.githubusercontent.com/AEADataEditor/replication-template-development/development/template-config.m) to the directory of the Matlab script you are running (see below how to run Matlab jobs)
- Adjust the options. 
- Add the line `config` to the main Matlab script.

Then

```
% Add this ONCE at the top of the program. Do NOT repeat it.
config
% wherever the hard-coded path appears, replace with
xlsread(fullfile(rootdir,'data.xlsx')
```

This works on any platform.

## Saving a figure

See [`saveas`](https://www.mathworks.com/help/matlab/ref/saveas.html)

```
saveas(fig,filename)
```

For instance

```
bar(x);
saveas(gcf,'Barchart.png')
```

(for the report, always save as PNG, as it is easier to integrate into the report)

## Making a Directory

If you an encounter an error that stems from the code attempting to write to a directory that does not exist, use the `mkdir` function. For example, to create a new folder called "newFolder":
```
[status, msg] = mkdir('newFolder')
```
This will create the new folder. If the operation succeeds in the folder creation, it will show the following (if it fails you will get a 0):
```
status = logical
   1
```

More info on this function can be found [here](https://www.mathworks.com/help/matlab/ref/mkdir.html).

### I am running a Matlab program, but nothing has happened for an hour?

First, check that Matlab is currently busy. Look in the bottom left corner of the Matlab window for text that says "Busy". If it is there, wait! Matlab replications tend to take longer than Stata replications, and can run for 1 or 2 days without signs of progress. The wait time varies heavily for different programs, but if it runs for several days with no signs of progress, ask Lars or Flavio.  

## I get an error `Undefined function or variable 'xyz'`?

Check the following for information on 'xyz'.

1. readme file
2. article
3. google

## The .m program is using a software extension to MATLAB called "Dynare"

Typically, you are not allowed to install this on the CCSS computers. 

However, it is not necessary to *install* Dynare, it is sufficient to unpack the ZIP files. Try the information below first if time permits:  

- Once on the computer with Dynare available, you will need to adjust the path within the Matlab program, telling it to find Dynare

> Example: on the Dynare VM server, this path is `C:\dynare\4.5.7\matlab`

> Example: on the old CISER nodes, this path is `S:\LDILab\dynare\(SOME VERSION)\matlab`

> Example: on the newer CCSS-Cloud nodes, this path is `L:\common\dynare\(SOME VERSION)\matlab`

- You should edit the master Matlab program of the project you are working on, either [editing or adding the following line](https://www.dynare.org/resources/quick_start/):
```
addpath  C:\dynare\4.5.7\matlab
```

or 

```
addpath  "S:\LDILab\dynare\(SOME VERSION)\matlab"
```

The Matlab program should now run, and call out to the Dynare software as needed.

If a specific version is mentioned and is not there, download it from the [Dynare website](https://www.dynare.org/download/) - choose the **ZIP** version. Then unzip it to the S drive (move it around if necessary so you get the same structure as in the example above, i.e. `S:\LDILab\dynare\(SOME VERSION)\matlab`). Then include the `addpath` command as before.

If you don't have access to the S drive yet, temporarily adjust the path in the Matlab program to where you have unzipped Dynare. Move the unzipped files to the S drive once you get access.
 
## Mention of MEX programs, what do I do?
(or: MEX files provided for Linux/MacOS, but you need to run on Windows)

- There should be `.cpp` files provided - if not, they should be requested from the author
- From within Matlab, run `mex name_of_file.cpp` (though this should also be provided by the author).

### Redirecting Matlab temporary directories

Matlab may write to temporary directories. If the filesystem is not large enough, it can be redirected.

```
#Create a job specific temp directory to avoid this
mkdir -p ~/matlabtmp/$PBS_JOBID
export MATLABWORKDIR=~/matlabtmp/$PBS_JOBID
```
## Running MATLAB without the desktop GUI

### Linux

```
matlab -nodisplay -r "addpath(genpath('.')); main" -logfile matlab.log
```

where `main.m` is the Matlab program you want to run (you omit the `.m` when calling it).

### Windows

See [these instructions](https://www.mathworks.com/matlabcentral/answers/102082-how-do-i-call-matlab-from-the-dos-prompt) for finding the Matlab binary on the system. However, this should work "out of the box" on CCSS-managed systems from the Bash prompt. 

```
start matlab -nosplash -nodesktop -minimize -r  "addpath(genpath('.'));main"  -logfile matlab.log
```

where `main.m` is the Matlab program you want to run (you omit the `.m` when calling it).

Note that this will still open a Matlab window in the background (check your taskbar). 

## Getting the filename of the program running

```
[~, thisFileName, ~] = fileparts(mfilename('fullpath'));
```

## Getting the Matlab versions and toolboxes

```
ver
```

## Unzipping files from within Matlab

```
display 'Unzipping a few large folders'
cd benchmark; unzip('benchmark.zip'); cd(rootdir);
cd sensitivity; unzip('sensitivity.zip'); cd(rootdir);
cd richer; unzip('richer.zip'); cd(rootdir);
```

## Also see

- [Docker tips for Matlab](https://github.com/labordynamicsinstitute/replicability-training/wiki/Docker-Tips)