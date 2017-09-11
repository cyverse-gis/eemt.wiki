# Running both Master and Worker Singularity containers on HPC


### Start worker node

*Example from UA HPC*

```
ssh $USER@hpc.arizona.edu
```

Select `ocelote` from the bastion.

Request a node (entire node or multiple nodes):

```
qsub -I -N ${USER}_singularity_worker -m bea -M ${USER}@email.arizona.edu -W group_list=${USER} -q standard -l select=1:ncpus=28:mem=168gb -l cput=56:0:0 -l walltime=2:0:0
```

Start the singularity container

```
module load singularity
singularity exec --home $PWD:/srv --pwd /srv --scratch /var/tmp --scratch /tmp --contain --ipc --pid /xdisk/tswetnam/imgs/eemt-current.img
```

### Start a master node
```
ssh $USER@hpc.arizona.edu
```

Select `ocelote` from the bastion.

Request a master node (only needs a single core):

```
qsub -I -N tswetnam_singularity_master -m bea -M tswetnam@email.arizona.edu -W group_list=tswetnam -q standard -l select=1:ncpus=1:mem=8gb -l cput=2:0:0 -l walltime=2:0:0
```

Start the singularity container

```
module load singularity
singularity exec --home $PWD:/srv --pwd /srv --scratch /var/tmp --scratch /tmp --contain --ipc --pid /xdisk/tswetnam/imgs/eemt-current.img
```
