# NUMA:
- The affinity of core and NUMA region: `numactl -H`
- On T4 with 8 NUMA, use `export OMP_PLACES="{0},{1},{2},{3}"`
- Launching with the local memory allocation policy for numactl: numactl -l <exec>. (SLURM --mem-bind?)

# Intel tools:
## APS: a quick performance report
```
mpirun aps ./<code> 
aps --report <aps output dir>
```
## VTune