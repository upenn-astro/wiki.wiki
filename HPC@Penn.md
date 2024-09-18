# Setup

1. Get an account for the GPC2 clusters at Penn. If you don't have one, contact your advisor.

2. Log in using:
```ssh -A <PennKey>@gpc2.sas.upenn.edu```.

Some form of two-factor authentication associated with your PennKey will be required, but this can be skipped if you set up [password-less logins with SSH](https://www.strongdm.com/blog/ssh-passwordless-login) (thanks Arpit!)

3. Set up appropriate and/or useful start-up commands.

Here are some useful modules to load in your `~/.bashrc` file:

```
module load gcc                                                                                               	 
module load git                                                                                 	 
module load automake/1.16.5                                                                                   	 
module load fftw/3.3.10                                                                                       	 
module add cfitsio/4.3.1
module load slurm/current
``` 

The last line is especially important if your allocation is located on the `mathm_compute` or `sanderson_compute` partitions. Without it you won't be able to use most SLURM functionalities!

If you need `anaconda`, you can either use ```module load miniconda/22.11.1``` or ```module load anaconda/2019.10``` and put that into your `~/.bashrc`. Use the former if you don't have a reason to use the latter.

To complete set-up, run these commands:

```
source ~/.bashrc
conda init
source ~/.bashrc
```

If you would like to use OpenMPI, either add this line to the end of `~/.bashrc`, or run:

```conda activate base-mpi-py310```

or if using `miniconda`:

```conda activate /usr/global/miniconda/22.11.1/envs/intel-mpi-py310```

If you would like to use a second Anaconda environment with different packages installed *on top* of the MPI-enabled environment, you can run:

```conda activate --stack <second env name>```

# Interactive nodes

```
salloc -p <partition name> -N 1 --exclusive srun --pty bash
```

will log you into an interactive node. However, your SSH agent will not be forwarded with this, so you may not be able to authenticate certain things like Github.

To allow SSH agent forwarding, first request a node:

```
salloc --partition=<partition name> --nodes=1 --exclusive
```

Then log in to the node you have been assigned based on the output of `salloc`. e.g. if you have been assigned `node46`, the output will read `salloc: Nodes node46 are ready for job`.

```
ssh -A <node name>
```

The partition name can be `mathm_compute` or `sanderson_compute` depending on whether you are in Mat or Robyn's groups, respectively.  If nodes aren't available, you can also instead use the `low` quality-of-service (QOS) instead of those partitions, to access wider GPC resources:

```
salloc -q low -N 1 --exclusive srun --pty bash
```

though note that your jobs could be killed on this low priority service.


# Running MPI

Example (needs `mpi4py` installed):
```
OMP_NUM_THREADS=8
mpirun -np 8 python -c 'from mpi4py import MPI ; comm = MPI.COMM_WORLD ; rank = comm.Get_rank() ; print(rank)'
```

This should print integers 0 to 7 inclusive, in a non-deterministic order.
This may hang or crash; we have had issues with running MPI on the clusters in the past.

If using 2 or less processes with `mpirun`, make sure to add the flag ```--bind-to none``` to make sure your MPI-enabled SLURM job uses all available threads on your node(s). See the [mpirun documentation here](https://www.open-mpi.org/doc/v3.0/man1/mpirun.1.php) for more information on this detail.

# Architecture on SLURM

* Each node has 64 CPU cores with a hyperthreading factor of 2, leading to 128 virtual cores.
* To match hyperthreading to the physical configuration, use ```OMP_NUM_THREADS=2``` (verify that this works!)

# Specifications and partitions

Partitions:
* Mat's group: ```mathm_compute``` (QOS: ```mathm```)
* Robyn's group: ```sanderson_compute``` (QOS: ```sanderson```, ```sanderson_longrun```, ```sanderson_dev```)

From Kyle:
```
Switch1 partitions:
- katifori_compute: node01
- compute: node[02-06]
- titan: node[07 - 08]
- tesla: node09
- highmem: node10
- highcore: node[11-13]
- sanderson_compute: node[14 - 23]
- bhuv_gpu: node24

Switch2 partitions:
- ulloa_compute: node[25 - 28]
- empmicro_compute: node[29 - 34]
- gpc2_compute: node[35 - 42]
- mathm_compute: node[43 - 52]
- mathm_gpu: node53 (2 Nvidia A40s)


Currently, nodes 43 - 52 are dedicated to Mat's group and are configured with
2x AMD EPYC 7343 16-core/32-thread @ 3.2 - 3.9 GHz (note: this may not be correct!)
1TB RAM
1.7 TB scratch (note: list path when found)
```

Some of the above info can be gleaned from
```
sinfo --all
```

If Mat's or Robyn's partitions are oversubscribed, you can try `gpc2_compute`.

Mat's compute node specification:
* Number of physical cores: 64
* Number of threads: 128
* Memory : 1 TB
* Number of nodes : 10
* Node names : node43 - node52
* Each node has 2x AMD EPYC 7543 16-core/32-thread @ 2.8 GHz

Mat's GPU node specification:
* Number of physical cores: 64
* Number of threads: 128
* GPUs : 2x Nvidia Ampere A40
* GPU memory : 48 GB each
* Memory : 512 TB
* Number of nodes : 1
* Node name: node53
* Node has 2x AMD EPYC 7343 16-core/32-thread @ 3.2 GHz
 


# GPC official documentation

May be outdated.

* [General documentation](https://computing.sas.upenn.edu/gpc)
* [SLURM for GPC2 usage](https://computing.sas.upenn.edu/gpc/job/slurm)

# Jupyter notebooks on GPC2 compute nodes

Moved [tutorial here](https://docs.google.com/document/d/1_4pqEbn8G8sN-gAfdxrXpL7obYb1ghIuuOSPlwJBqKc/edit?usp=sharing) (requires Penn SAS login).

# Visual Studio Code on an interactive node

See [here](https://stackoverflow.com/a/66389686).

# Mat's Storage

Mat's group will use the following disks:
```
/data5: 91 TB
/data6: 91 TB
/data7: 91 TB
```

Let's use `/data7` as temporary scratch space. Create a folder there with your username. Then use that directory as a staging space for all your temporary work.

Let's use `/data5` and `/data6` as a shared archive for all useful data, e.g. Mat will sync Planck and ACT data there.  If you would like to store something there that is widely useful, please consult with Mat first.  Anything you put in /data5 and /data6 should have `mathm-users` group ownership with group read+write permissions.

# Robyn's Storage

Robyn's group will use the following:
```
/data9
/data10
/data11
/data12
/data13
/data14
```
# GPU Nodes

On an interactive GPU node, you can run
```
nvidia-smi
```

to get info on GPU usage.