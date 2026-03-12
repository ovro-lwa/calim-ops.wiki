## Using Slurm

⚠️ After finishing, always do squeue to check if the job is still in the status of R (running), if yes, do scancel to end the session, and release the resource to the system.

### 

### Resource

Calim cluster

(2024-Sep-19)

Partition: general (10)

48 CPU, 512GByte memory, 2 GPU (RTX A4000, 16GByte)

<img width="1868" alt="image" src="https://github.com/user-attachments/assets/49ce9c96-0a30-4670-b043-c81b2e33ba9f">


### Slurm basics

Full guide: [https://slurm.schedmd.com/quickstart.html](https://slurm.schedmd.com/quickstart.html)

Commands

```bash
sinfo # print the overview of the Slurm system
squeue # show the current queue, including the running and queueing jobs, with jobID
scancel <job id> # cancel the (running/queueing) job, the resource will be released
```

#### Single node

To run a compute task, prepare an SBATCH script like:

```bash
#!/bin/bash
#SBATCH --job-name=solar-test
#SBATCH --nodes=1
# BATCH --ntasks-per-node=10
#SBATCH --mem=32G
#SBATCH --time=2:00:00

conda activate my_env
cd /fast/user

srun ./my_executable
```

Slurm will put this into the queue, and when the resource is available, this job will run on *one node*


## Multi-node job

Will have ntasks and ntasks-per-node to set the resource to apply

```bash
#!/bin/bash
#SBATCH --job-name=solar-test
#SBATCH --partition=general
#SBATCH --ntasks=10
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=12
#SBATCH --mem=32G
#SBATCH --time=14:00:00
#SBATCH --output=/lustre/user/%j.out
#SBATCH --error=/lustre/user/%j.err
#SBATCH --mail-user=pz47@njit.edu

conda activate my_env
cd /fast/user

srun ./my_executable
```
This will send `my_executable` to 10 tasks in 10 nodes to run simultaneously 


Inside every task, it will have environment variables: 

```python
import os

task_id = int(os.environ.get('SLURM_PROCID', 0))
task_count = int(os.environ.get('SLURM_NTASKS', 1))
```
Then use `$SLURM_PROCID` to arrange the work.

as another example, the following script
```python
import os
import socket
import time

def main():
    # Get the task ID and total number of tasks from SLURM environment variables
    task_id = int(os.environ.get('SLURM_PROCID', 0))
    task_count = int(os.environ.get('SLURM_NTASKS', 1))

    hostname = socket.gethostname()
    print(time.ctime(),f"SLURM_PROCID: {task_id}, SLURM_NTASKS: {task_count}, Hostname: {hostname}")
    # should print correct task_id and task_count and hostname
    
    # here can be your task assigned to worker number {task_id}

if __name__ == "__main__":
    main()
```

will have the following output in the log.out

<img width="524" alt="image" src="https://github.com/user-attachments/assets/417552dc-0c12-4250-bc07-d7bbabdc52eb">

#### Interactive

To do small tests and analysis interactively on the compute node, use:
```bash
srun --time=03:00:00 --cpus-per-task=<N cpu> --mem=16G --pty bash
```
it will give you three hour access to the bash on any compute node if the resource is available.

⚠️ After finishing, always do `squeue` to check if the job is still in the status of R (running), if yes, do `scancel` to end the session, and release the resource to the system.

## Resolving Down state for nodes

Sometimes nodes will have a STATE of "down". E.g.:

```
> sinfo
PARTITION       AVAIL  TIMELIMIT  NODES  STATE NODELIST
general*           up   infinite      1  idle* lwacalim06
general*           up   infinite      2  down* lwacalim[00-01]
general*           up   infinite      8   idle lwacalim[02-05,07-10]
lowprio            up   infinite      1  idle* lwacalim06
lowprio            up   infinite      2  down* lwacalim[00-01]
lowprio            up   infinite      8   idle lwacalim[02-05,07-10]
lowprio_limited    up   infinite      1  idle* lwacalim06
lowprio_limited    up   infinite      6   idle lwacalim[04-05,07-10]
solar              up   infinite      1  idle* lwacalim06
solar              up   infinite      4   idle lwacalim[05,07-09]
nointerrupt        up   infinite      2  down* lwacalim[00-01]
nointerrupt        up   infinite      4   idle lwacalim[02-04,10]

```

This will prevent those nodes from running jobs. To clear this state, use this command:

```
sudo scontrol update nodename=lwacalim10 state=resume
```

for each node that is affected.

## Setup of Partitions

We have five partitions to support a variety of workloads. To see them (and their state):

```
> sinfo
PARTITION       AVAIL  TIMELIMIT  NODES  STATE NODELIST
general*           up   infinite     11   idle lwacalim[00-10]
lowprio            up   infinite     11   idle lwacalim[00-10]
lowprio_limited    up   infinite      7   idle lwacalim[04-10]
solar              up   infinite      5   idle lwacalim[05-09]
nointerrupt        up   infinite      6   idle lwacalim[00-04,10]
```

If a job is submitted without a partition specified, then it goes to `general`.

## Gracefully Suspending slurm processing

If we need to prioritize the Cal-Im cluster for any specific purpose (e.g., the REASON test), we can suspend slurm scheduling. This will set the nodes into a `DRAIN` state, which will continue any ongoing job but accept not new jobs. To suspend processing, log in as pipeline user, then:

```
sudo scontrol update PartitionName=lowprio_limited State=DRAIN
```

Repeat for all partitions.

To bring them back:

```
sudo scontrol update PartitionName=lowprio_limited State=UP
```

Repeat for all partitions.