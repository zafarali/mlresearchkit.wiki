Related topics: [Reinforcement Learning on ComputeCanada](https://github.com/zafarali/mlresearchkit/wiki/Reinforcement-Learning-on-ComputeCanada#roboschool).

# Running experiments with multiple seeds

If you need to run the same experiments with `n` different seeds, you could technically make a bash script and request `n` cpus and use a combination of `&` and `wait` to run the experiments. However, a more efficient way that takes advantage of `backfilling` is to use jobarrays:

Add the following header: `#SBATCH --array=0,1,2`
and write you `sbatch` script in the same way as before. however, now instead of specifying a seed do:

```
python run_mnist.py -e $EPOCHS -a $ARCHITECTURE -nl $NON_LINEARITY --seed $SLURM_ARRAY_TASK_ID
```

`$SLURM_ARRAY_TASK_ID` just returns one of the numbers `0, 1, 2`.

## Waiting for arrays to complete before plotting

Often analysis/plotting will happen once the job has completed. With job arrays this can be more complicated if you are not familiar with `dependencies`:

```
sbatch my_job_array_task.sh # record the Job ID
sbatch --dependency=afterany:JOB_ID_HERE plotting_script.sh
```

This will wait until ALL the jobs from the array complete before running `plotting_script.sh`. More useful goodies here: https://hpc.nih.gov/docs/job_dependencies.html

 



# Storage

## Checking how much data you have stored
A quicker alternative to `du -sh ./` might be to use `diskusage_report`

# Scheduling
## Checking your (group) priority
Replace cpu/gpu with the allocation you want to check and `prof1` with the name of your prof

```sshare -A def-prof1_{cpu,gpu} -al``` 

## Cluster status

See how busy the cluster is (how many running, queued vs idle jobs) by using `partition-stats`

# Software
## Wheelhouse on ComputeCanada

Includes Tensorflow and PyTorch! `ls /cvmfs/soft.computecanada.ca/custom/python/wheelhouse/`

## Modules