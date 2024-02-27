# For HPC
```
module use /home/qusim/modulefiles   # can be put in your ~/.bashrc
module av
```
- I found both the system intel compiler/MPI and gcc/MPICH work well (for my 512-node parallel jobs)
- Just use `ml sys/intelmpi` or `ml gcc8/mpich`
- Slurm script is the standard one.

# Note for preparing basic and MPI env with default GCC 8.5
- For a quick start, use the follow to access thru module
```
module use /home/qusim/modulefiles   # can be put in your ~/.bashrc
module av
```

## Install UCX 1.15
```
module purge
PKG_ROOT=/home/qusim/gcc8
../configure --prefix=${PKG_ROOT}/ucx-1.15  \
  --with-knem=/opt/knem-1.1.4.90mlnx2  --with-mlx5-dv --with-ib-hw-tm \
  --enable-compiler-opt=1 --enable-mt --enable-cma  --with-rdmacm \
  --disable-doxygen-doc --disable-doxygen-dot --disable-doxygen-man --disable-doxygen-html --disable-doxygen-pdf
# make/install
###  --with-rc --with-ud --with-dc --with-dm  --with-sse42
```
## Install OpenMPI 4.1.6
```
module purge
PKG_ROOT=/home/qusim/gcc8
../configure --prefix=${PKG_ROOT}/openmpi-4.1.6 --enable-mpirun-prefix-by-default \
             --with-slurm=/usr --with-ucx=${PKG_ROOT}/ucx-1.15 \
             --with-knem=/opt/knem-1.1.4.90mlnx2 --with-hcoll=/opt/mellanox/hcoll \
             --with-platform=../contrib/platform/mellanox/optimized --without-xpmem
#make/install
```
## Install OpenBLAS 0.3.26
```
make -j10
make install PREFIX=/home/qusim/gcc8/OpenBLAS-0.3.26
```
## Install Python
- Use py3.10 as cython seems not support py3.11.
- And remember to install `pip3 install qsearch qfactor qiskit cirq matplotlib cython rqcp Scikit-Quant qat memory_profiler` after.
```
module purge
PREFIX=/home/qusim/gcc8/Python-3.10.13
../configure --enable-shared --prefix=${PREFIX} LDFLAGS=-Wl,-rpath=${PREFIX}/lib \
             --enable-optimizations
```
# Prepare quantum simulator environments

## XACC
- First, I installed curl-8.5 because the system has no `libcurl-devel` package.
```
module purge
PKG_ROOT=/home/qusim/gcc8
../configure --with-openssl --prefix=${PKG_ROOT}/curl-8.5
```
- Then, install XACC of [the latest commit](https://github.com/eclipse/xacc/commit/d1edaa7ae53edc7e335f46d33160f93d6020aaa3).
- XACC did not use MPI directly. The parallelism is thru its ExaTN backends.   
```
module purge
module load python openblas
PKG_ROOT=/home/qusim/gcc8
PYTHONROOT=/home/qusim/gcc8/Python-3.10.13
OPENBLASLIB=${PKG_ROOT}/OpenBLAS-0.3.26/lib/libopenblas.so
export PATH=${PKG_ROOT}/curl-8.5/bin:${PATH}
cmake .. -Wno-dev -DCMAKE_INSTALL_PREFIX=${PKG_ROOT}/xacc -DXACC_BUILD_EXAMPLES=TRUE -DXACC_BUILD_TESTS=TRUE \
         -DCPR_FORCE_USE_SYSTEM_CURL=OFF     -DCURL_INCLUDE_DIR=${PKG_ROOT}/curl-8.5/include -DCURL_LIBRARY=${PKG_ROOT}/curl-8.5/lib/libcurl.so \
         -DPython_EXECUTABLE=`which python3` -DPython_LIBRARIES=${PYTHONROOT}/lib -DPython_INCLUDE_DIR=${PYTHONROOT}/include/python3.10 \
         -DBLAS_LIBRARIES=${OPENBLASLIB}     -DLAPACK_LIBRARIES=${OPENBLASLIB}
```
## [ExaTN](https://github.com/ORNL-QCI/exatn) (devel commit)
```
module purge
module load python openblas sys/openmpi
PKG_ROOT=/home/qusim/gcc8
EXATN_ROOT=${PKG_ROOT}/exatn
PYTHONROOT=${PKG_ROOT}/Python-3.10.13
cmake .. -Wno-dev -DCMAKE_INSTALL_PREFIX=${EXATN_ROOT} \
  -DCMAKE_BUILD_TYPE=Release -DEXATN_BUILD_TESTS=TRUE \
  -DBLAS_LIB=OPENBLAS -DBLAS_PATH=${PKG_ROOT}/OpenBLAS-0.3.26/lib \
  -DMPI_LIB=OPENMPI   -DMPI_ROOT_DIR=${MPI_HOME} \
  -DPython_EXECUTABLE=`which python3` -DPython_LIBRARIES=${PYTHONROOT}/lib -DPython_INCLUDE_DIR=${PYTHONROOT}/include/python3.10 \
  -DENABLE_CUDA=False
  #-DPython_FIND_VIRTUALENV=ONLY
```
## [TNQVM](https://github.com/ORNL-QCI/tnqvm)
```
module purge
module load python openblas sys/openmpi
XACC_ROOT=/home/qusim/gcc8/xacc
EXATN_ROOT=/home/qusim/gcc8/exatn
cmake .. -DXACC_DIR=${XACC_ROOT} -DEXATN_DIR=${EXATN_ROOT} -DTNQVM_MPI_ENABLED=TRUE
```
