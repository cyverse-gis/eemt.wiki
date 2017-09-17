On the [University of Arizona HPC](https://confluence.arizona.edu/display/UAHPC/Training) Singularity is already installed as a `module` which can be loaded at any time. 

You need to runr jobs from compute nodes on the HPC, rather than the login node which you land in after using `ssh` to log into the system.

###### Note: *You must be logged into a VPN to view HPC manual if you off campus*.

1) Log into UA HPC 

```
ssh ${USER}@hpc.arizona.edu
```
From the Bastion select `ocelote` or `elgato`

2) Request a worker node (or ten!):

Request one node (16 cores) on `elgato`:

```
bsub -Is bash
```

Request one node (28 cores), for two hours (28 * 2 hours = 56 cpu time [cput]), on `ocelote`:

```
 qsub -I -N ${USER}_singularity -m bea -M ${USER}@email.arizona.edu -W group_list=${USER} -q standard -l select=1:ncpus=28:mem=168gb -l cput=56:0:0 -l walltime=2:0:0
```

### Create an `/xdisk/`

*To create an `/xdisk` you need to be on the HPC's login node*

Make sure you have enough space on your HPC account for the singularity image file (~4 Gb). You may need to create an `xdisk/${USER}`.

[Instructions on UA HPC for creating `xdisk/`](https://confluence.arizona.edu/display/UAHPC/Using+xdisk)

```
xdisk -c query
```

Create a 500 Gb xdisk for 45 days
```
xdisk -c create -m 500 -d 45
```
## Getting the image from the workflow.

We have scripted the `run-master` and `run-worker` shell files to pull the container from `shub://` automatically.

```
cd
mkdir git
cd git
git clone https://github.com/cyverse-gis/eemt
```

Run the solar radiation container with the example DEM provided in the `example/` folder

```
cd eemt/sol
./run-master examples/mcn_10m.tif
```

## Copying and running the container from Singularity Hub `shub://`

```
module load singularity
```

```
singularity --version
```

Pull the container from `shub://`

```
singularity pull shub://tyson-swetnam/eemt-singularity-dev:master
```

Run the container as `shell`

```
singularity shell shub://tyson-swetnam/eemt-singularity-dev:master
```

Inside the container, set the Python PATH:

```
$ export PATH=/opt/eemt/bin:/opt/eemt/grass-7.2.0/bin:$PATH
```

## Run Singularity

For an interactive shell:

```
$ singularity shell eemt-singularity-dev-master.img
```

Execute commands inside the container directly:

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
