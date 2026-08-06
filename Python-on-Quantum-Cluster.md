# Prerequisite
- Install MobaXterm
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
- Firstly you need to setup the python venv for your project. On `quantum`, install your venv on the faster folder `/raid` as. Let's install the venv `mypy` into `/raid/ysli`:
```
$ mkdir -p /raid/ysli                          # add your working folder
$ uv venv /raid/ysli/rl                        # init the venv
$ source  /raid/ysli/rl/bin/activate           # activate the venv 
$ uv pip install qutip torch gymnasium         # install py libraries
$ uv pip install matplotlib
```
- Note: The venv installed in `/raid` is local and you won't see it on another nodes. Instead, you can also install your venv in `/home`, which is slower but you will use it no matter which nodes you are. 

# Use the venv
- Now, run your python code. 
- I've put ysli's reinforce learning code in `/home/ysli/rlqubit`. For example,
```
$ ssh dgx111
$ cd rlqubit
$ ls -l                                # you will see the code `rlqubit.py`
$ source  /raid/ysli/rl/bin/activate   # activate prepared venv
$ python rlqubit.py                    # Run your code
```
- If you want to cancel the run, just type `Ctrl-C` several times. 
- If your python support multicore, you can control how many core you want to use when running a python:
```
$ OMP_NUM_THREADS=10 python rlqubit.py
```