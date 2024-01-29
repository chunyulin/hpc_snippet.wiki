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
## TNQVM
## ExaTN

