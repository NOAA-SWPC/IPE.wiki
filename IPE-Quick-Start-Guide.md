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