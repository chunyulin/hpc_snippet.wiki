# Some issue:

## ExaTN
Support only GCC due to lots of gnu-specific compiler flags like `-fprofile-arcs -ftest-coverage` for TPLS.
### T3
- T3 basicly OK.
- But it keeps finding system python3.6 even though another module has been loaded.
    - Ignore it, or stick to python 3.6 venv.
- Example:
```
cat /home/p00lcy01/QSim/QUICKSTART
```
  
### T2
- T2 has linking error `undefined reference omp_*` for the TPLS.

## XACC
- T3 has no `/usr/include/curl/system.h` but it seems `curl-devel` has been installed. -- Consider to DIY.
 