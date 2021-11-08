You may be asked to compute on BioHPC's ECCO Linux nodes (f.i., for very long-running jobs, or for very large memory).

## Request an account

Go to the [BioHPC account request page](https://biohpc.cornell.edu/NewUserRequest.aspx), requesting specifically joining the ECCO group and lv39 (Lars') "lab"

## Reserve a node

- Go to [BioHPC Reservations page](https://biohpc.cornell.edu/lab/labres.aspx), choose "Restricted", and reserve a node:
  - cbsuecco02: up to 7 days
  - all others: up to 3 days
  - in both cases, renewable

## Access a node

See [Getting Started Guide](https://biohpc.cornell.edu/lab/userguide.aspx?a=quickstart), but SSH is the best path (if you don't need graphical applications).

## Notes

### Shared directory

Your default home directory (`/home/NETID`) is not shared among group users (same as on CISER). Use `/home/ecco_lv39` instead.

### Using Stata

- To use Stata version 16, execute one of the following commands before running `stata-mp`:

   `/usr/local/stata16/stata-mp` or `export PATH=/usr/local/stata16:$PATH` 

- Ensure that the tmp directory being used is running on the BioHPC /workdir space, by running the following commands before executing your program(s):
   ```
   export STATATMP=/workdir/netid/tmp
   mkdir $STATATMP
   ```

- Don't run Stata interactively via SSH. Instead, execute the program by the following:
   `stata-mp -b do master.do`

### Using Matlab

To execute a Matlab program (example - program called `main.m`) from the command line:

`matlab -nodisplay -r "addpath(genpath('.')); main"`

### Utilize tmux

Cheatsheet: https://gist.github.com/MohamedAlaa/2961058

1. Login via SSH
2. Launch tmux with a session name that makes sense, e.g. `tmux new -s AEAREP-xxxx`
3. Launch your Matlab, Stata, etc job
4. Disconnect from tmux: `ctrl-b d`. You don't need to press this both Keyboard shortcut at a time. First press "Ctrl+b" and then press "d".
5. Log out of SSH

Next time:

1. Login via SSH
2. Reconnect to your tmux session: `tmux a -t AEAREP-xxxx`
3. If you forgot what session, `tmux ls`


*Note:* When logged into the compute node, you can call `ps ux` to see all your running jobs.

### Using Docker

The BioHPC `docker` command is `docker1`, see [here](https://biohpc.cornell.edu/lab/userguide.aspx?a=software&i=340#c) for more details. All files that are shared via the `-v` option must reside on `/workdir/NETID` and cannot be shared across nodes. To get the files to `/workdir/NETID`, the following commands can be used, assuming that your files are in `/home/ecco_lv39/Workspace/aearep-$AEAREP`: 

- Sync to `workdir`:

```
AEAREP=12345
[[ -d /workdir/$(id -nu) ]] || mkdir /workdir/$(id -nu)
rsync -auv /home/ecco_lv39/Workspace/aearep-$AEAREP/ /workdir/$(id -nu)/aearep-$AEAREP/
```

- Sync back to shared drive (once computations are done, or at any time

```
AEAREP=12345
rsync -auv /workdir/$(id -nu)/aearep-$AEAREP/ /home/ecco_lv39/Workspace/aearep-$AEAREP/ 
```