# On the OpenSHMEM

OpenSHMEM compiler is available thru the OpenMPI on our ARM N1 machine.

One can study OpenSHMEM thru the [OSU-benchmark](https://mvapich.cse.ohio-state.edu/benchmarks/) that provides a set of micro benchmark on the unit MPI/OpenSHMEM/UPC functions.

After login, you should see the modules available on the system
```
chris@node1:/work$ module av
----------------------------------------------------------- /etc/environment-modules/modules -----------------------------------------------------------
openmpi/5.0.2
```

Using `module load openmpi`, one can use MPI/OpenSHMEM C/C++ compiler. (TODO: UPC compiler need extra installation steps.)
```
mpicc / mpicxx / oshcc / oshcxx
```

## OSU
I've install OSU suite in `/work/osu/`, where you can see lots of unit test functions for MPI/OpenSHMEM. For example, the binary ` /work/osu/libexec/osu-micro-benchmarks/openshmem/osu_oshm_get` has source code in `/work/lin/osu-micro-benchmarks-7.3/c/openshmem/osu_oshm_get.c`. Try to figure out the foundation of OpenSHMEM and the logic of benchmarks.
