# Prepare basic and MPI env with default GCC 8.5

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

# Prepare quantum simulator environments

## XACC
First, I installed curl-8.5 w/o SSL because there is no `curl/system.h` on the system. If we need to contact other quantum devices on the cloud, we may need SSL back.
```
module purge
PKG_ROOT=/home/qusim/gcc8
../configure --without-ssl --prefix=${PKG_ROOT}/curl-8.5
```
Then, install XACC.
```
module purge
module load python
PKG_ROOT=/home/qusim/gcc8
cmake .. \
  -DCMAKE_INSTALL_PREFIX=${PKG_ROOT}/xacc \
  -DXACC_BUILD_EXAMPLES=TRUE \
  -DXACC_BUILD_TESTS=TRUE \
  -DCURL_INCLUDE_DIR=${PKG_ROOT}/curl-8.5.0/include
```
## ExaTN
```
module purge
#openmpi
PKG_ROOT=/home/qusim/gcc8
EXATN_ROOT=${PKG_ROOT}/exatn
cmake .. -Wno-dev -DCMAKE_INSTALL_PREFIX=${EXATN_ROOT} \
  -DCMAKE_BUILD_TYPE=Release -DEXATN_BUILD_TESTS=TRUE \
  -DBLAS_LIB=OPENBLAS -DBLAS_PATH=${PKG_ROOT}/OpenBLAS-0.3.26/lib \
  -DMPI_LIB=OPENMPI   -DMPI_ROOT_DIR=${PKG_ROOT}/openmpi-4.1.6 \
  -DENABLE_CUDA=False 
  #-DPython_FIND_VIRTUALENV=ONLY
```
## TNQVM
```
module purge
XACC_ROOT=/home/qusim/gcc8/xacc
EXATN_ROOT=/home/qusim/gcc8/exatn
cmake .. -DXACC_DIR=${XACC_ROOT} -DEXATN_DIR=${EXATN_ROOT} -DTNQVM_MPI_ENABLED=TRUE
```
