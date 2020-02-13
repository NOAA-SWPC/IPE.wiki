The Ionosphere Plasmasphere Electrodynamics (IPE) model can be configured and built as standalone model or as interoperable model component for coupled applications based on the [National Unified Operational Prediction Capability (NUOPC) Layer](https://www.earthsystemcog.org/projects/nuopc/).

IPE uses a standard [GNU build system](https://www.gnu.org/software/automake/manual/html_node/GNU-Build-System.html) to configure and build the model on multiple platforms.

## Downloading/cloning IPE
### master branch
```
git clone https://github.com/NOAA-SWPC/IPE.git
```
### 'my_feature' branch/tag
```
git clone -b my_feature https://github.com/NOAA-SWPC/IPE.git
```

## Configuring IPE

### Dependencies

IPE requires an MPI Fortran compiler and the HDF5 parallel library. Supported compilers are:
* GNU/Clang
* IBM
* Intel
* PGI

Intel compilers are recommended and IPE configuration script will look for the Intel MPI compiler first.
If your platform uses modules to setup access to installed software packages, make sure to load all required modules to have access to the Fortran compiler and to the MPI and HDF5 libraries, including additional dependencies. For example, on Hera, the required modules are:

```
module load intel/18.0.5.274
module load impi/2018.0.4
module load hdf5parallel/1.10.5
module load szip/2.1
```

Note that module `szip/2.1` is a dependency of `hdf5parallel/1.10.5` and needs to be loaded in order to run IPE.

For suggestions on which module combinations to use on supported platforms, look at the module files included in the coupled GSMWAM-IPE system in [GSMWAM-IPE/modulefiles](https://github.com/NOAA-SWPC/GSMWAM-IPE/tree/master/modulefiles).

### Configuration options

A full list of configuration options can be obtained by typing `./configure --help`.
The following flags can be helpful when building IPE for development or production purposes:

* Optional Features
```
  --enable-coupling       enable IPE coupling infrastructure (default: yes)
  --enable-safe-fp        enable value-safe floating-point arithmetic
                          (default: yes).
  --enable-debug          enable debug mode (default: no).
```

* Optional Packages
```
  --with-hdf5=yes/no/PATH location of h5pcc for parallel HDF5 configuration
  --with-esmf=yes/no/PATH provide (PATH) or retrieve (yes) location of ESMF
                          makefile fragment (default: yes)
```

## Building IPE

### Standalone IPE

```
$ cd IPE/
$ autoreconf -fvi   (in case the makefile.am files changed)
$ ./configure --disable-coupling --prefix=<my_ipe_install_path>
$ make -j
$ make install
```
These steps will create the standalone `ipe.x` executable in the `<my_ipe_install_path>/bin` directory.

### Coupled IPE

Building IPE as component of a coupled application is usually done through the build system of the coupled application itself.
For details on how to build IPE as a component of the GSMWAM-IPE coupled system, please see the [Quick Start Guide to GSMWAM-IPE](https://github.com/NOAA-SWPC/GSMWAM-IPE/wiki/Quick-start-guide-to-GSMWAM-IPE).

### Clean/Distclean

```
$ make clean
$ make distclean
```

### Creating a tarball

```
$ make dist
```
This command will create a gzipped tar file under `IPE/` whose name includes the ipe version, _e.g._ `ipe-0.0.1.tar.gz`.