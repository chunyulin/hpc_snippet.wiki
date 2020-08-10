# Submission script
```
#SBATCH --nodes=1 --ntasks-per-node=8 --cpus-per-task=1
#SBATCH --gres=gpu:8

module purge
module load pgi/2020 nvidia/cuda/10.1

export SLURM_MPI_TYPE=pmix_v2
export OMPI_MCA_mtl=mxm
export OMPI_MCA_mtl_mxm_np=0
export OMPI_MCA_pml=ucx
export UCX_RNDV_THRESH=1024
export UCX_MEMTYPE_CACHE=n
export OMPI_MCA_btl="^tcp"           ## VASP fail w/o this!
export OMPI_MCA_coll_hcoll_enable=0  ## VASP segfault if enabled.
export OMPI_MCA_coll_hcoll_np=0
## Slurm will set OMP_NUM_THREADS to --cpus-per-task

srun --cpu_bind=v,cores ./vasp_std
```

# Compile OpenMPI-4.0.4 with PGI/2020
```
module load pgi/2020
module load nvidia/cuda/10.1

PKG_ROOT=/opt/ohpc/pkg/qchem

CPP=cpp CC=pgcc CXX=pgc++ CXXFLAGS=-O2 FC=pgfortran FCFLAGS=-O2         \
./configure --prefix=${PKG_ROOT}/pgi/openmpi-4.0.4-ucx19                \
            --with-ucx=${PKG_ROOT}/ucx-1.9.x  --with-cuda=${CUDA_HOME}  \
            --build=x86_64-redhat-linux       --enable-mpi-fortran      \
            --enable-mpirun-prefix-by-default                           \
            --enable-openib-rdmacm-ibaddr                               \
            --with-verbs=/usr --with-slurm=/usr  --with-zlib=/usr       \
            --with-hwloc=/usr --enable-hwloc-pci --with-libevent=/usr   \
            --with-pmix=/opt/ohpc/admin/pmix                            \
            --with-platform=contrib/platform/mellanox/optimized         \
            --with-knem=/opt/knem-1.1.3.90mlnx1                         \
            --with-mxm=/opt/mellanox/mxm --with-hcoll=/opt/mellanox/hcoll
```

# VASP makefile
```
# Precompiler options
CPP_OPTIONS= -DHOST=\"TWCC-PGI-ACC\" \
             -DMPI -DMPI_BLOCK=8000 -DMPI_INPLACE -Duse_collective \
             -Davoidalloc -Dqd_emulate  -Duse_bse_te -Dtbdyn \
             -Dvasp6      -Dfock_dblbuf -D_OPENACC           \
             -DUSENCCL    -Dqd_emulate

CPP        = $(PGIFC) -Mpreprocess -Mfree -Mextend -E $(CPP_OPTIONS) $*$(FUFFIX)  > $*$(SUFFIX)

PGIFC      := pgfortran
FC         = mpif90 -acc -ta=tesla:cc70,cuda10.1
FCL        = mpif90 -acc -ta=tesla:cc70,cuda10.1 -pgc++libs

FREE       = -Mfree
FFLAGS     = -Mnoupcase -Mbackslash -Mlarge_arrays
OFLAG      = -fast
DEBUG      = -Mfree -O0 -traceback

#==== NCCL ====
NCCLLIB = /opt/ohpc/pkg/qchem/nccl-2.7.8/lib
LLIBS       += -L$(NCCLLIB) -lnccl -Wl,-rpath,$(NCCLLIB)

#==== FFT / LAPACK ====
FFTW       ?= /opt/ohpc/pkg/qchem/pgi/fftw-3.3.8
LLIBS      += -L$(FFTW)/lib -lfftw3 -lfftw3_threads -Wl,-rpath,$(FFTW)/lib
INCS       += -I$(FFTW)/include
CUDA       = -Mcudalib=cublas -Mcudalib=cufft -Mcudalib=cusolver -Mcuda
LLIBS      += -llapack -lblas $(CUDA)

#==== QD ====
QD          ?= /opt/ohpc/pkg/qchem/pgi/qd-2.3.22
LLIBS       += -L$(QD)/lib -lqdmod -lqd -Wl,-rpath,$(QD)/lib
INCS        += -I$(QD)/include/qd

#=======================
OBJECTS    = fftmpiw.o fftmpi_map.o fftw3d.o fft3dlib.o

# Redefine the standard list of O1 and O2 objects
SOURCE_O1  := pade_fit.o
SOURCE_O2  := pead.o

# Workaround a bug in PGI compiler up to and including version 18.10
#OFLAG_IN   = -fast -ta=tesla:nollvm
#SOURCE_IN  := xcspin.o

# For what used to be vasp.5.lib
CPP_LIB    = $(CPP)
FC_LIB     = $(PGIFC)
CC_LIB     = pgcc
CFLAGS_LIB = -O
FFLAGS_LIB = -O1 -Mfixed
FREE_LIB   = $(FREE)

OBJECTS_LIB= linpack_double.o getshmem.o

# For the parser library
CXX_PARS   = pgc++ --no_warnings

# Normally no need to change this
SRCDIR     = ../../src
BINDIR     = ../../bin
```

# Compile UCX-1.9.x with default gcc-4
```
module load nvidia/cuda/10.1

PKG_ROOT=/opt/ohpc/pkg/qchem

CFLAGS="-Wno-error=nested-externs -Wno-error=shadow -Wno-error=maybe-uninitialized" \
./contrib/configure-release --prefix=${PKG_ROOT}/ucx-1.9.x  \
  --disable-doxygen-doc --disable-doxygen-dot --disable-doxygen-man --disable-doxygen-html --disable-doxygen-pdf \
  --enable-compiler-opt=1 \
  --enable-mt --enable-cma --with-verbs=/lib64 \
  --with-cuda=${CUDA_HOME} --with-gdrcopy --with-rdmacm  \
  --with-rc --with-ud --with-dc --with-mlx5-dv --with-ib-hw-tm --with-dm --with-cm \
  --with-knem=/opt/knem-1.1.3.90mlnx1 --with-sse42 --with-avx
```

# Compile NCCL-2.7.8 with default gcc-4
```
module load nvidia/cuda/10.1

PKG_ROOT=/opt/ohpc/pkg/qchem
make -j16 NVCC_GENCODE="-gencode=arch=compute_70,code=sm_70" BUILDDIR=${PKG_ROOT}/nccl-2.7.8
```

# Compile QD-2.3.22
```
module load pgi/2020

PKG_ROOT=/opt/ohpc/pkg/qchem
CC=pgcc CXX=pgc++ FC=pgf90 \
./configure --enable-shared --enable-ieee-add --prefix=${PKG_ROOT}/pgi/qd-2.3.22
```
