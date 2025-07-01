# First thing
- The default password is `XXX`. Use `passwd` to change your password right after the first logging into the console.
- Jupyterhub at `https://.../jupyter/`. 

# Overview
The quantum cluster includes one CPU-based login node (`quantum`) and 11 work node (`dgx[101-111]`), each has 8xV100 GPU. There are two main usage scenarios that were mostly used:
1. JupyterHub notebooks for single-node development.
2. SLURM job submissions from the console for multi-GPU or multi-node workloads.
Typically, one use Jupyter for proof-of-concept (PoC) development and then scale it up to multiple GPU/nodes via SLURM as needed.

The Quantum cluster uses a BeeGFS parallel file system mounted at `/beegfs`, which serves as the shared storage for user home directories and system-wide packages. This storage is accessible from each node via the InfiniBand network. While convenient, the shared storage may be slower when handling a large number of small files (e.g., a Python virtual environment). In such cases, consider using the local scratch space available on each node at `/raid` for improved I/O performance.

# Python
A cluster-wide conda python were installed in `/opt/conda`. You can always make your virtual environment from it by `python -m venv <my_venv>`(PyPI style) or via conda or other approaches. See `/beegfs/_venv/NOTE.md` for detail.

## System-wide python virtual environment
Python venv with pyTorch installed: `cuQuantum 24 + Qiskit 1.1 [sys]` and `Pennylane/Torch for QLSTM [sys]`. You can use it now for simple torch project in JupyterHub notebook. Common python packages such as numpy, matplotlib, and so on were already included. Check `/beegfs/_venv/*` if interested in tech details. 
 
## User-defined python virtual environment:
You can setup your venv and make it visable on Jupyter notebook. The example procedure are:
1. **Setup a usual python venv** by `pip -mvenv /path/to/the/venv` or other approaches. The path can be on the shared or local space. For the later, make sure the jupyter notebook were running on the node of that local space. I usually install it in `/raid/<id>/ENV/<venv>` and rsync copy them to the node needed.
2. **Install necessary packages**: go to the venv first by `source /path/to/the/venv/bin/activate`, install desired packages in addtion to `pip install notebook` for accessible by jupyter.
3. **Make it visible in Jupyter**: Jupyter keep the metadata of each venv in `~/.local/share/jupyter/kernels/<venv>/kernel.json`. You can use the existing one as template and modify the path path. Copy by `cp -r /home/lincy/.local/share/jupyter/kernels/af2 ~/.local/share/jupyter/kernels/<venv>`. And modify `kernel.json` for
   - path at L2
   - display_name, 
   - and the first item in the PATH env.   
 

# Software stack
## Module environment
- Use `ml av`, `ml <module_name>`, or `ml purge` to list, load, and purge module(s).
## MPI
-  There are a working version of OpenMPI built by system gcc. Use it by `ml openmpi/5.0.4`, which can be used for building your MPI-enabled python venv by `pip install mpi4py`.  

## SLURM
- Use `sinfo`, `squeue`, `sbatch`, `scancel` to check the cluster status and check, submit, and cancel the jobs.
