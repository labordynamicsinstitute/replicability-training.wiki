These are instructions for creating, running and managing a specific CISER instance. This is to be used only for replications that require additional software to be installed (and that software is not available on the regular version of CISER).

## Pre-requisites
- If you are working from home (or off-campus), make sure to install and run the Cornell VPN. You can find instructions on how to do that here: [https://it.cornell.edu/cuvpn](https://it.cornell.edu/cuvpn)
- Make sure to have a working CISER ACCOUNT 
- You need Microsoft Remote Desktop installed.

## Accessing the project
- You will need to request access to the project on Red Cloud. You can do so [here](https://www.cac.cornell.edu/services/external/RequestCACid.aspx).
- You will request an account under lv39_0002.
- If you need additional assistance, contact Florio Arguillas.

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

## Allocate IP address
In the Eucalyptus Dashboard:
1. On the left, click on Elastic IP addresses under NETWORK & SECURITY. 
2. Allocate Elastic IP Address, allocate 1 address.
3. Under actions, select "Associate with Instance" and select the appropriate instance.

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






