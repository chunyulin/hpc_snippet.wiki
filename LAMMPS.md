# Run LAMMPS on Twnia-2
* A KOKKOS version compiled via gcc7 



# Build on Twnia-2 with KOKKOS/GPU
This instruction tell you how to compile LAMMPS with KOKKOS that supports modern parallel framework like OpenMP, MPI, and CUDA.

    module purge
    module load cmake ffmpeg nvidia/cuda/10.0 compiler/gnu/7.3.0
    module use /home/p00lcy01/modulefiles
    module load gcc7/openmpi/3.1.6             ### Or build your own OpenMPI

    SRC=/work/p00lcy01/lammps

    cmake -D LAMMPS_MACHINE=kokkos -D CMAKE_INSTALL_PREFIX=/home/p00lcy01/LAMMPS.gcc7.stable  \
      -D BUILD_SHARED_LIBS=yes  \
      -D PKG_USER-REAXC=yes -D PKG_VORONOI=yes  -D DOWNLOAD_VORO=yes \
      -D PKG_ASPHERE=yes    -D PKG_MANYBODY=yes -D PKG_USER-COLVARS=yes -D PKG_COMPRESS=yes\
      -D PKG_MOLECULE=yes   -D PKG_KSPACE=yes   -D PKG_RIGID=yes        -D PKG_REPLICA=yes  \
      -D PKG_COLLOID=yes    -D PKG_BODY=yes     -D PKG_DIPOLE=yes       -D PKG_GRANULAR=yes -D PKG_POEMS=yes \
      -D PKG_KOKKOS=yes  \
      -D KOKKOS_ARCH="SKX;Volta70" -D KOKKOS_ENABLE_CUDA=yes -D KOKKOS_ENABLE_OPENMP=yes \
      -D CMAKE_CXX_COMPILER=${SRC}/lib/kokkos/bin/nvcc_wrapper \
      ../cmake
   
    make; make install



# Case study:
## reax/c
* Ref: [Parallel reactive MD](https://docs.lib.purdue.edu/cgi/viewcontent.cgi?article=1017&context=prism)
* See the [talks about LAMMPS KOKKOS Package](https://lammps.sandia.gov/workshops/Aug19/talk_moore.pdf)

