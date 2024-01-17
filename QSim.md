# Some issue:

## ExaTN
Support only GCC due to lots of gnu-specific compiler flags like `-fprofile-arcs -ftest-coverage` for TPLS.
### T3
- T3 basicly OK.
- But it keeps finding system python3.6 even though another module has been loaded.
    - Ignore it, or stick to python 3.6 venv.
- Build GCC with MKL ok. But python run has errors even with LD_PRELOAD mkl stuff.
```
INTEL MKL ERROR: /opt/ohpc/Taiwania3/pkg/intel/2022.2/mkl/2022.1.0/lib/intel64/libmkl_avx512.so.2: undefined symbol: mkl_sparse_optimize_bsr_trsm_i8.
Intel MKL FATAL ERROR: Cannot load libmkl_avx512.so.2 or libmkl_def.so.2.
```
  
### T2
- T2 has linking error `undefined reference omp_*` for the TPLS.

## XACC
- T3 has no `/usr/include/curl/system.h` but it seems `curl-devel` has been installed. -- Consider to DIY.
 