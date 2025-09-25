# Quick start for JTVAE
I've prepared a python virtual environment (pip-based) for a quick start for JTVAE in case you did't have one:
<br>(Anyone should be able to access my /work folder if under the same accounting group) 
```
module use /work/p00lcy01/pubmodules     ## you can put this line into your ~/.bashrc
ml python
source /work/p00lcy01/ENV/jtvae/bin/activate
``` 

A boilerplate of slurm submission script:
```
#!/bin/bash
#SBATCH -A GOV113080             ### <~~ change to yours
#SBATCH --job-name=jtvae-prop
#SBATCH --partition=dev
#SBATCH --ntasks=1 --gres=gpu:1  ### <~~ Max 8 GPU; check by "scontrol show nodes"
#SBATCH --cpus-per-task=12       ### Each GPU has max 12 core
#SBATCH --time=2:00:00

ml python
source /work/p00lcy01/ENV/jtvae/bin/activate

srun hostname
srun nvidia-smi

JTVAE_CPU_PATH="/work/p00lcy01/JTVAE/JTVAE/CPU-P3"   ### <~~ Change to your JTVAE root
export PYTHONPATH=$JTVAE_CPU_PATH

WRK=`pwd`
echo $WRK
cd $WRK

PRE="${JTVAE_CPU_PATH}/fast_molvae/preprocess.py"
TRA="../Raw-Data/ZINC/train.txt"
DIR="zinc-processed-train"
OUT="preprocess-train.out"

python $PRE -t $TRA       \
            -n 100 -j 36  \
            -d $DIR       \
            >& $OUT
```
