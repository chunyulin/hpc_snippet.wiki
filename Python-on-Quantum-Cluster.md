# Prerequisite
- Install a ssh client such as `MobaXterm`, if you were using Windows system
- Login to `quantum.nchc.org.tw` with your ID/PW.
- Once login to `quantum`, you can ssh login to the computing nodes `dgx101-dgx111` by, for example, 
```
$ ssh dgx111
$ nvidia-smi   # check GPUs status
$ lscpu        # check CPU status
$ w            # Check the CPU loading currently   
```
- To transfer files between your Windows to Linux server, you should choose `SFTP protocol` for `SSH-browser type` in the session config.
- Note: On quantum cluster, `/home` are shared among nodes but `/raid` are faster local disk. Data in `/raid` on different nodes `dgx1XX` is different.  

# Prepare your python virtual enviornment
- Firstly you need to setup the python venv for your project. On `quantum`, install your venv on the faster folder `/raid` as. Let's install the venv `mypy` into `/raid/YOUR_ID`:
```
$ mkdir -p /raid/YOUR_ID                            # prepar your working folder
$ uv venv /raid/YOUR_ID/mypy                        # init the venv
$ source  /raid/YOUR_ID/mypy/bin/activate           # activate the venv 
$ uv pip install qiskit qiskit-aer                  # install py libraries
$ uv pip install matplotlib
```
- Note: The venv installed in `/raid` is local and you won't see it on another nodes. Instead, you can also install your venv in `/home`, which is slower but you will use it no matter which nodes you are. 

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