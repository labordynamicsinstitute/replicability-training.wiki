These are instructions for connecting to a specific CISER Custom Red Cloud Machine. This is to be used only for replications that require additional software to be installed (and that software is not available on the regular version of CISER).

## Pre-requisites
- If you are working from home (or off-campus), make sure to install and run the Cornell VPN. You can find instructions on how to do that here: [https://it.cornell.edu/cuvpn](https://it.cornell.edu/cuvpn)
- Make sure to have a working CISER ACCOUNT 
- You need Microsoft Remote Desktop installed.

## Important information for replicators
The process of your replication will be a bit different when you need to use the CISER Custom Red Cloud Machine. 
   - First assess which parts of the code require additional software beyond Matlab, Stata, etc.
   - Use your existing CISER account (or personal computer) to run ALL programs and code that DO NOT require extra software
   - Once you are sure that only the remaining parts of the replication require additional software, then follow the instructions below for connecting to the custom CISER machine
   - :rotating_light: Be sure to notify your supervisor when you first log in to the custom CISER and as soon as you log off of it. Be efficient with your time using this machine because LDI is charged for use of it. 

## Logging onto the CISER Custom Red Cloud Machine
You will access the custom machine the same way you do CISER, but with one change
1. If you are connecting via VPN, make sure your connection is active. If you are connecting from campus, proceed to the next step.
2. Open the remote desktop application you use for accessing CISER
3. Under Computer, type the following IP address: (see IP address below, e.g. `128.84.8.xxx`)
4. Under User name, Type `ciserrsch\abc123_RS` (use your `ciserrsch` login name)
5. Press Connect

## Software and Machines 
Machines have all the software usually installed on CISER images. In addition, the following software is installed to satisfy some use cases:

| Software                                                              | 128.84.8.130  | 128.84.9.50             | 128.84.9.245 | 128.84.9.177|
|-----------------------------------------------------------------------|---------------|-------------------------|--------------|-------------|
| Matlab                                                                | R2018a        |                         | R2020a       | R2020a |
| [Dynare](https://www.dynare.org/)                                     | 4.5.7, 4.6.1  |                         |              | |
| [Gurobi Optimizer](https://www.gurobi.com/downloads/gurobi-software/) |               |                         | 9.0.3        ||
| Sourcetree - a Git client for Bitbucket                               |  x            |  x                      | x            | |
| VS Code - a text/code editor similar to Atom                          |  x            |  x                      | x            | |
| Java                                                                  |  x            |                         | x            | |
| R                                                                     |               | 3.6                     |              | |
| Visual Studio                                                         |               | Community 2015, 2019    |              | |
| [CE Fortran](https://www.ce-fortran.com/)                             |               |                         |              |x|
| Intel compilers                                                       |               | Parallel Studio XE 2020 | |
| Microsoft Office                                                      |               |                         | 2019         |

## [Old]
NOTE:
1. There's a bug with Git on Shared filesystems. While you can run software on the shared drive across all CISER nodes, including this instance (i.e., the U: drive), any Git action will fail using the command line tools.
2. As a workaround, you can do one of two things:
  - on the instance, go into "This PC" -> "C" -> "Users" -> (NetID) -> "Documents" and clone the repository there. However, BEWARE that this will be wiped if you delete the instance! Be sure to commit everything again before leaving.
  - you can do all Git actions on the regular CISER nodes (e.g., rsch101.ciserrsch.cornell.edu), such as cloning, committing, and pushing, as long as you do it all on the U: drive.