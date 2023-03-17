Docker can be run on desktops, or on BioHPC, or on CAC RedCloud under certain conditions. A few notes.

## Docker images

- Created by dataeditors (generic): [https://hub.docker.com/u/dataeditors](https://hub.docker.com/u/dataeditors). Includes Stata images.
- Created by AEA Data Editor (specific to certain manuscripts): [https://hub.docker.com/u/aeadataeditor](https://hub.docker.com/u/aeadataeditor)
- Other useful:
  - Gurobi:
  - Matlab: [https://hub.docker.com/r/mathworks/matlab](https://hub.docker.com/r/mathworks/matlab)

These images are referenced on the Docker or Singularity command line as:

- `docker [options] dataeditors/stata13:2021-06-09` or `docker [options] mathworks/matlab:r2020b`
- `singularity pull docker://mathworks/matlab:r2020b`

## Specific tips

### BioHPC

`docker` on BioHPC is replaced by `docker1`, see [BioHPC documentation](https://biohpc.cornell.edu/lab/userguide.aspx?a=software&i=340#c)

### Matlab

License server needs to be accessible (on campus or via VPN):

```
docker run -it --rm -e MLM_LICENSE_FILE=27000@infrastructure3.tc.cornell.edu mathworks/matlab:r2020b
```
to obtain shell or

```
docker run -it --rm -e MLM_LICENSE_FILE=27000@infrastructure3.tc.cornell.edu \
  -v "$(pwd)":/project \
  -w /project \
  mathworks/matlab:r2020b \
  matlab -nodisplay -r "addpath(genpath('.')); main"
```
to run some code contained in the file `main.m`.

### Singularity

Singularity is an alternate mechanisms, and can run Docker images. For instance,
```
export MLM_LICENSE_FILE=27000@infrastructure3.tc.cornell.edu
singularity pull docker://mathworks/matlab:r2020b
singularity run matlab_r2020b.sif
```
will run Matlab on BioHPC. If enabling the Cornell VPN, this will also work from a workstation/laptop.

