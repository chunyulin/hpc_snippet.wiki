# Run LAMMPS on Twnia-2

The [stable branch of LAMMPS](https://github.com/lammps/lammps/tree/stable) has been compiled with gcc7. See the example below.

## SLURM script (for 1 GPU)
    
    #!/bin/bash
    #SBATCH --nodes=1 --ntasks-per-node=1 --cpus-per-task=4
    #SBATCH --gres=gpu:1

    module purge
    module load ffmpeg nvidia/cuda/10.0 compiler/gnu/7.3.0
    module use /home/p00lcy01/modulefiles
    module load gcc7/openmpi/3.1.6

    LAMMPS_ROOT=/home/p00lcy01/LAMMPS.Mar2020.gcc7
    export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK}
    export LD_LIBRARY_PATH=${LAMMPS_ROOT}/lib:${LD_LIBRARY_PATH}

    SRUN="srun --cpu-bind=v,cores --accel-bind=v,g -m block:block"

    ### Run with GPU/KOKKOS
    ${SRUN} ${LAMMPS_ROOT}/bin/lmp_kokkos -k on g 1 -sf kk -pk kokkos newton on -in in.lj
    
    ### Run with OPT
    #${SRUN} ${LAMMPS_ROOT}/bin/lmp_kokkos -sf opt -in in.lj

    ### Run with OMP (reax/c/omp not support per-atom stress)
    #${SRUN} ${LAMMPS_ROOT}/bin/lmp_kokkos -sf omp -pk omp ${OMP_NUM_THREADS} -in in.lj
    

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
## reax/c + kokkos with 12k atoms: ~6x speedup from 32-core to 1 V100

    kk_g1/out_Si100_800K.reaxc:Performance: 0.252 ns/day, 95.106 hours/ns, 14.604 timesteps/s
    kk_g2/out_Si100_800K.reaxc:Performance: 0.280 ns/day, 85.835 hours/ns, 16.181 timesteps/s
    kk_g4/out_Si100_800K.reaxc:Performance: 0.296 ns/day, 81.010 hours/ns, 17.145 timesteps/s
    kk_opt/out_Si100_800K.reaxc:Performance: 0.140 ns/day, 170.864 hours/ns, 8.129 timesteps/s
    opt/out_Si100_800K.reaxc:Performance: 0.156 ns/day, 153.622 hours/ns, 9.041 timesteps/s
    kk_p04c08/out_Si100_800K.reaxc:Performance: 0.040 ns/day, 593.770 hours/ns, 2.339 timesteps/s
    kk_p08c04/out_Si100_800K.reaxc:Performance: 0.038 ns/day, 638.061 hours/ns, 2.177 timesteps/s
    kk_p32c01/out_Si100_800K.reaxc:Performance: 0.040 ns/day, 597.267 hours/ns, 2.325 timesteps/s

    kk_g1_/out_Si100_800K.reaxc:Performance: 0.250 ns/day, 96.026 hours/ns, 14.464 timesteps/s
    kk_g2/out_Si100_800K.reaxc:Performance: 0.276 ns/day, 86.937 hours/ns, 15.976 timesteps/s
    kk_p04c08/out_Si100_800K.reaxc:Performance: 0.040 ns/day, 593.770 hours/ns, 2.339 timesteps/s
    

* Ref: [Parallel reactive MD](https://docs.lib.purdue.edu/cgi/viewcontent.cgi?article=1017&context=prism)
* See the [talks about LAMMPS KOKKOS Package](https://lammps.sandia.gov/workshops/Aug19/talk_moore.pdf)

