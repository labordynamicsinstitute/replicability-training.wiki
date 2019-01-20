These are instructions for connecting to a specific CISER Custom Red Cloud Machine. This is to be used only for replications that require additional software to be installed (and that software is not available on the regular version of CISER).

## Pre-requisites
- If you are working from home (or off-campus), make sure to install and run the Cornell VPN. You can find instructions on how to do that here: [https://it.cornell.edu/cuvpn](https://it.cornell.edu/cuvpn)
- Make sure to have a working CISER ACCOUNT 
- You need Microsoft Remote Desktop installed.


## Logging onto the new instance
On your computer:

1. Open Microsoft Remote Desktop.
2. Click on "New"
3. Connection name: same as the instance name
   * IP: add the elastic IP previously created
4. Then enter user credentials (see also [CISER's page](https://ciser.cornell.edu/computing/computing-help/how-to-login/)
   *     `Username: ciserrsch\netID`
   *     `Password: your usual CISER password.`
5. Connect.
6. Install the software
7. Do the replication

NOTE:

1. There's a bug with Git on Shared filesystems. While you can run software on the shared drive across all CISER nodes, including this instance (i.e., the U: drive), any Git action will fail using the command line tools.
2. As a workaround, you can do one of two things:
  - on the instance, go into "This PC" -> "C" -> "Users" -> (NetID) -> "Documents" and clone the repository there. However, BEWARE that this will be wiped if you delete the instance! Be sure to commit everything again before leaving.
  - you can do all Git actions on the regular CISER nodes (e.g., rsch101.ciserrsch.cornell.edu), such as cloning, committing, and pushing, as long as you do it all on the U: drive.