# Compile OpenACC code

OpenACC is supported by PGI compiler. You can simply compile a OpenACC code with PGI with an `-acc` flag:

    module load pgi/2020
    pgcc -acc <your code.cpp>


# Submit an OpenACC code

An example slurm script on Twnia-2 look like:

    #! /bin/bash
    #SBATCH -A GOV108017          ### <--- change to your account ID
    #SBATCH -J acc_test
    #SBATCH -p gtest
    #SBATCH --nodes=1             ### <--- ask for 1-node
    #SBATCH --ntasks-per-node=1   ### <--- each node has 1 MPI task
    #SBATCH --cpus-per-task=4     ### <--- each MPI has 4 threads. Note that each GPU allows max 4-core
    #SBATCH --gres=gpu:1          ### <--  ask 1 GPU for each node
    #SBATCH --time=0:30:00        ### <--  Max willtime, it cannot be greater than the limit by the queue.

    module load pgi/2020
    srun ./<your code>    ### <-- srun will determine the MPI/core from the config above.
 
Then, submit the job by `sbatch <script>`
   
### See more example of OpenACC:
* [Tutorial from NVidia](https://devblogs.nvidia.com/openacc-example-part-1/)
* [Example code from NVidia](https://github.com/NVIDIA-developer-blog/code-samples)

