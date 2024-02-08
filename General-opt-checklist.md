# NUMA:
- The affinity of core and NUMA region: `numactl -H`
- On T4 with 8 NUMA, the in-socket is low, so we can treat it like 2. The compiler can usually do better than us. For memory-bound programs, using 112-core has only marginal speedup over 56 with `export OMP_PLACES="{0:56}:2:56 or sockets"`. 
- Launching with the local memory allocation policy for numactl: numactl -l <exec>. (SLURM --mem-bind?)

# Intel tools:
See [Intel's guide](https://www.intel.com/content/www/us/en/docs/vtune-profiler/cookbook/2023-0/profiling-mpi-applications.html) on APS and VTune.
## APS: a quick performance report
```
mpirun aps ./<code> 
aps --report <aps output dir>
```
## VTune