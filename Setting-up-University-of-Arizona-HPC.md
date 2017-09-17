# UA HPC

On the [University of Arizona HPC](https://confluence.arizona.edu/display/UAHPC/Training) where [Singularity](http://singularity.lbl.gov/) is already installed.

###### Note: *You must be logged into the UA network or VPN to view HPC manual*.

1) Log into UA HPC Bastion and select `ocelote`

```
ssh ${USER}@hpc.arizona.edu
```

2) Request a worker node (or ten!):

Requests 1 entire node (16 cores) on ElGato:

```
bsub -Is bash
```

Requests 1 entire node (28 cores) for two hours on Ocelote:

```
 qsub -I -N ${USER}_singularity -m bea -M ${USER}@email.arizona.edu -W group_list=${USER} -q standard -l select=1:ncpus=28:mem=168gb -l cput=56:0:0 -l walltime=2:0:0
```

### Create an `/xdisk/`

Create the `/xdisk` from the login node

Make sure that you have enough space on your HPC account for the `eemt.img` Singularity image file (~6.3 Gb). You may need to create an `/xdisk/username/` and place the container in a directory.

[Instructions on UA HPC](https://confluence.arizona.edu/display/UAHPC/Using+xdisk)

```{bash}
xdisk -c query
```

If there is no allocation space, create a 500 Gb xdisk for 45 days

```
xdisk -c create -m 500 -d 45
```

### Copy the singularity image to the HPC system

```
cd /xdisk/${USER}/
mkdir imgs
cd /xdisk/${USER}/imgs
```

copy the container from `shub://`

```
singularity pull shub://tyson-swetnam/eemt-singularity-dev:master
```

Run the container

```
singularity run shub://tyson-swetnam/eemt-singularity-dev:master
```

Inside the container, set the Python PATH:

```
$ export PATH=/opt/eemt/bin:/opt/eemt/grass-7.2.0/bin:$PATH
```

## Run Singularity

For an interactive shell:

```
$ singularity shell eemt-singularity-dev.img
```

Or you can execute commands inside the container directly:

```
$ singularity exec eemt-singularity-dev.img grass72 --version
```

### Setting up UA HPC w/o using password and DUO security

If you haven't done so, create an .ssh key, [generic instructions here](https://www.digitalocean.com/community/tutorials/ssh-essentials-working-with-ssh-servers-clients-and-keys)

```
ssh-keygen
```

After you've created the key you can use your pub key `~/.ssh/id_rsa.pub` to go ahead and ssh into the UA HPC

```
cat ~/.ssh/id_rsa.pub | ssh ${USER}@hpc.arizona.edu "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

You will have to enter your password and DUO security one last time. You will see that you're not logged into the HPC after this process completes.

Now go ahead and log back in using your user id name

```
ssh ${USER}@hpc.arizona.edu
```

### Request 1 node on Ocelote

To start a job on Ocelote I can use a basic `qsub`, e.g.

```
$ qsub -I -N job_name -m bea -M ${USER}@email.arizona.edu \
  -W group_list=group_name -q standard -l select=1:ncpus=28:mem=168gb \
  -l cput=28:0:0 -l walltime=1:0:0
```

Alternately, I can use a shell file (see [ocelote_pbs.sh](https://github.com/tyson-swetnam/eemt-singularity-dev/blob/master/ua_hpc/ocelote_pbs.sh) in this repo)

To start the shell file

```
$ . ocelote_pbs.sh
```

[Manage Running Jobs](https://confluence.arizona.edu/display/UAHPC/Running+Jobs)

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
