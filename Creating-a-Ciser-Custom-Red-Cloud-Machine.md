These are instructions for creating, running and managing a specific CISER instance. This is to be used only for replications that require additional software to be installed (and that software is not available on the regular version of CISER).

## Pre-requisites
- If you are working from home (or off-campus), make sure to install and run the Cornell VPN. You can find instructions on how to do that here: [https://it.cornell.edu/cuvpn](https://it.cornell.edu/cuvpn)
- Make sure to have a working CISER ACCOUNT 
- You need Microsoft Remote Desktop installed.

## Some basics
An 'instance' is like a computer, except in the cloud. You should first check if there is a useful instance that somebody has used in the past, you might be able to re-use it. If so, go to [Restart an instance](#restart-an-instance), otherwise continue to [Setting up the Virtual CISER instance](#setting-up-the-virtual-ciser-instance).
## Setting up the Virtual CISER instance
1. Go to: [euca44.cac.cornell.edu](https://euca44.cac.cornell.edu)
   - `Account: ciser0029`
   - `Username: your CAC ID` (usually Cornell NetID)
   - `Password: your CAC password` (not NetID password, not CISER password...)
3. [May not be needed] On the left under NETWORK & SECURITY, click on "Key Pairs" and create a new pair
>   Name: netID_key
4. On the left under INSTANCES, launch new instance
5. When selecting the image to build the new server, select the image starting with "CISER_" 
6. Select the type of instance that the paper requires. Normally, you would just select the smallest (m1.small).
   Name it. Press "next".
7. Select the key that you previously created; select the default security group; ignore "role".
8. Give the instance a MEANINGFUL name (e.g., Matlab-w-Dynare)
8. Launch the instance.

## Restart an instance
1. Go to: [euca44.cac.cornell.edu](https://euca44.cac.cornell.edu)
   - `Account: ciser0029`
   - `Username: your CAC ID` (usually Cornell NetID)
   - `Password: your CAC password` (not NetID password, not CISER password...)
2. Go to "Stopped instances"
3. If necessary, you can edit the Instance information, such as changing the "Instance Type". Always use the smallest feasible instance type, but if that doesn't work, stop the instance, change the type, and start it again.
3. In the **...** menu, click on "Start"

The instance will restart. 

## Turning the instance off again
The instance incurs costs while it is running. When the task is done (and nobody else is using it - check around!) turn it off.
1. Do not simply click on "Shutdown" in the Windows menu, that doesn't actually stop it.
1. Go to: [euca44.cac.cornell.edu](https://euca44.cac.cornell.edu)
   - `Account: ciser0029`
   - `Username: your CAC ID` (usually Cornell NetID)
   - `Password: your CAC password` (not NetID password, not CISER password...)
2. go to INSTANCES 
3. select the instance, and under "actions" click on "Stop". 


## Logging onto the new instance 
In the Eucalyptus Dashboard
9. On the left, click on Elastic IP addresses under NETWORK & SECURITY. 
10. Allocate Elastic IP Address, allocate 1 address.
11. Under actions, select "Associate with Instance" and select the appropriate instance.
On your computer:
1. Open Microsoft Remote Desktop.
1. Click on "New"
1. Connection name: same as the instance name
   * IP: add the elastic IP previously created
1. Then enter user credentials (see also [CISER's page](https://ciser.cornell.edu/computing/computing-help/how-to-login/)
   *     `Username: ciserrsch\netID`
   *     `Password: your usual CISER password.`
1. Connect.
1. Install the software
1. Do the replication
NOTE:
1. There's a bug with Git on Shared filesystems. While you can run software on the shared drive across all CISER nodes, including this instance (i.e., the U: drive), any Git action will fail using the command line tools.
2. As a workaround, you can do one of two things:
  - on the instance, go into "This PC" -> "C" -> "Users" -> (NetID) -> "Documents" and clone the repository there. However, BEWARE that this will be wiped if you delete the instance! Be sure to commit everything again before leaving.
  - you can do all Git actions on the regular CISER nodes (e.g., rsch101.ciserrsch.cornell.edu), such as cloning, committing, and pushing, as long as you do it all on the U: drive.



