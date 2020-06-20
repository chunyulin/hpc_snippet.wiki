# Compilation
We use toolchain `module load intel/2018 nvidia/cuda/10.1`


# Note:
* For MPI-rank per GPU, MPS mode and "nvidia-smi -i $GPU -c EXCLUSIVE_PROCESS" can force "process aggregation" for better performance (~%25 for 8 GPU). Bur users cannot do that w/o permission. Can sysadmin add that config before the job start?
* VASP6 cannot be compiled with CUDA 10 + Intel/2020, use instead intel/2018
```
In file included from /opt/ohpc/pub/nvidia/cuda/cuda-10.1/include/cuda_runtime.h(83),
                 from potlok.cu(0):
/opt/ohpc/pub/nvidia/cuda/cuda-10.1/include/crt/host_config.h(89): error: #error directive: -- unsupported ICC configuration! Only ICC 15.0, ICC 16.0, ICC 17.0, ICC 18.0 and ICC 19.0 on Linux x86_64 are supported!
  #error -- unsupported ICC configuration! Only ICC 15.0, ICC 16.0, ICC 17.0, ICC 18.0 and ICC 19.0 on Linux x86_64 are supported!
```