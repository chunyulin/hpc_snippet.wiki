# Overview
The quantum cluster includes one CPU-based login node (`quantum`) and 11 work node (`dgx[101-111]`), each has 8xV100 GPU. There are two main usage scenarios that were mostly used:
1. JupyterHub notebooks for single-node development.
2. SLURM job submissions from the console for multi-GPU or multi-node workloads.
Typically, one use Jupyter for proof-of-concept (PoC) development and then scale it up to multiple GPU/nodes via SLURM as needed.

The Quantum cluster uses a BeeGFS parallel file system mounted at `/beegfs`, which serves as the shared storage for user home directories and system-wide packages. This storage is accessible from each node via the InfiniBand network. While convenient, the shared storage may be slower when handling a large number of small files (e.g., a Python virtual environment). In such cases, consider using the local scratch space available on each node at `/raid` for improved I/O performance.

# Prerequisite
- Install a ssh client such as `MobaXterm`, if you were using Windows system
- Login to this machine with your ID/PW.
- Once login to `quantum`, you can ssh login to the computing nodes `dgx101-dgx111` by, for example, 
```
$ ssh dgx111
$ nvidia-smi    # check GPUs status
$ lscpu         # check CPU status
$ w             # Check the CPU loading currently   
```
- To transfer files between your Windows to Linux server, you should choose `SFTP protocol` for `SSH-browser type` in the session config.
- Note: On quantum cluster, `/home` are shared among nodes but `/raid` are faster local disk. Data in `/raid` on different nodes `dgx1XX` is different.  

# Prepare your python virtual enviornment
- Firstly you need to setup the python venv for your project. On `quantum`, install your venv on the faster folder `/raid` as. Let's install the venv `mypy` into `/raid/YOUR_ID`:
```
$ mkdir -p /raid/YOUR_ID                            # prepar your working folder
$ uv venv /raid/YOUR_ID/mypy                        # init the venv. Install uv by your self. Or replace `uv` by `python -m venv`
$ source  /raid/YOUR_ID/mypy/bin/activate           # activate the venv 
$ uv pip install ipykernel                          # need ipykernel to be registered as a Jupyter kernel
$ uv pip install matplotlib qiskit qiskit-aer       # install your preferred packages 
```
- Note: The venv installed in `/raid` is local and you won't see it on another nodes. Installing venv in `/home` will be convenient but way way slower. As a balanced workaround, I perfer using `rsync` to synchronized local data to the target nodes. For example, if my jupyter working node changed to `dgx111`, I will copy the venv from the original node by 
   ```
   rsync -avz dgx107:/raid/YOUR_ID/mypy dgx111:/raid/YOUR_ID/
   ```

# Use the venv
- Now, run your python code. For example,
```
$ ssh dgx111
$ source  /raid/YOUR_ID/mypy/bin/activate   # activate prepared venv
$ python your_code.py                       # Run your code
```
- If you want to cancel the run, just press `Ctrl-C` several times. 
- If your python support multicore, you can control how many core you want to use when running a python:
```
$ OMP_NUM_THREADS=10 python your_code.py
```

# Jupyter notebook on Quantum
- Just goto `https://quantum.nchc.org.tw/jupyter` and login with your account.
- Jupyter searches user-defined kernels in `${HOME}/.local/share/jupyter/kernels`. To register your venv as a jupyter kernel, activate the target venv in CMD and run:
```
## assume you have activate the venv by `source mypy/bin/activate` 
$ python -m ipykernel install --user --name <register_name> --display-name "Env (mypy)"
```
- You can check the registered kernels by `jupyter-kernelspec list`, which is located in `${HOME}/.local/share/jupyter/kernels/`. You can remove it manually or by `jupyter-kernelspec remove <register_name>`.


# Job scheduler & Others
For long-running or large-scale workloads, submit batch jobs from the head (login) node to the scheduler instead of executing them manually on compute nodes. Learn how to use:

## SLURM
- Use `sinfo`, `squeue`, `sbatch`, `scancel` to check the cluster status and check, submit, and cancel the jobs.

## Module environment
- Use `ml av`, `ml <module_name>`, or `ml purge` to list, load, and purge module(s).

## MPI
-  There are a working version of OpenMPI built by system gcc. Use it by `ml openmpi/5.0.4`, which can be used for building your MPI-enabled python venv by `pip install mpi4py`.  
