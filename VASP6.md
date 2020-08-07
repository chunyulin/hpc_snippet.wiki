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

