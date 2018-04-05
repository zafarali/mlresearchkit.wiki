# Storage

## Checking how much data you have stored
A quicker alternative to `du -sh ./` might be to use `diskusage_report`

# Scheduling
## Checking your (group) priority
Replace cpu/gpu with the allocation you want to check and `prof1` with the name of your prof

```sshare -A def-prof1_{cpu,gpu} -al``` 

# Software
## Wheelhouse on ComputeCanada

Includes Tensorflow and PyTorch! `ls /cvmfs/soft.computecanada.ca/custom/python/wheelhouse/`

## Modules