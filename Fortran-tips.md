Fortran can come in several flavors, the most frequent being Intel Fortran and GNU Fortran. The former can be run on all platforms (Windows, Mac, Linux) but may perform differently on these. The latter is typically found on Linux.

## Intel Fortran

Through compiler versions 2019.x, these are typically installed, and may require a license. On Windows, requires additional software (Visual Studio - not Code! - and various libraries.

> We have an installation in the CISER VMs. Ask.

### As Docker

From 2021.x on, Intel also offers a license-free Docker solution. This makes it much simpler - at least on Linux - to run compilers. See [Intel page](https://software.intel.com/content/www/us/en/develop/documentation/get-started-with-intel-oneapi-hpc-linux/top/using-containers.html). In a nutshell, if you already have Docker installed,

#### Running the Intel Docker version of the Fortran compiler

This works on a generic Linux box:

```
docker pull intel/oneapi-hpckit
cd /place/to/code
```
and then
```
docker run -v $(pwd):/workspace -w /workspace -it intel/oneapi-hpckit
```

which starts the Docker image, mapping the directory `place/to/code` to the directory `/workspace` within the Docker image.
Then
```
cd /workspace
ifort code.f90
./a.out
```

> We have a Ubuntu CISER VM with Docker pre-installed. Ask.

This works on BioHPC:

```
docker1 pull intel/oneapi-hpckit
docker run -it intel/oneapi-hpckit
```
The directory `/workdir/(USERID)` is automatically mapped to `/workdir` within the Docker image:

```
ifort code.f90
./a.out
```


### As Singularity

(Not yet run - see [BioHPC singularity instructions](https://biohpc.cornell.edu/lab/userguide.aspx?a=software&i=543#c) and [Intel support for Singularity containers](https://github.com/intel/oneapi-containers/tree/master/images/singularity).)