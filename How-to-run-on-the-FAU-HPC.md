# Instructions:
### 0. Get an account. 
TODO: Somebody of our team already organized this, so we can just ask them how the process was for completion sake. 
You can get an account via ...

### 1.HCP-Portal
FAU Students can log in to the [HCP-Portal](https://portal.hpc.fau.de/ui/user) with a connection via their "Benutzererkennung".
There you can accept pending invitations and your account will be set up within the next day.
Once your account has been set up, you can also view it here. 

### 2. Choosing what cluster to run on. 
I think we need to run on [TinyGPU](https://doc.nhr.fau.de/clusters/tinygpu/) since the others require more specific application forums and may shoot above our use-case.

### 3. SSH setup:
Create an SSH Key via a Terminal/Powershell/ect `ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_nhr_fau`
You need to enter a password twice. Then you will recieve a message like:

`Your identification has been saved in EXAMPLE_LOCATION_fau
Your public key has been saved in EXAMPLE_LOCATION_fau.pub***
The key fingerprint is: ***
The key's randomart image is: ***`

Save the information.

Navigate to the `EXAMPLE_LOCATION` and open the `.pub` file. 

### 4. Seccure Connection
While off campus (not in FAU.fm or Eduram): cshpc.rrze.fau.de 
When on campus: 
- Go back to the [HCP-Portal](https://portal.hpc.fau.de/ui/user).
- Click on Add new SSH Key
- Copy everything from the `.pup` file into Key Content.
- Give your connection a name, such that you can access it.
- Click on submit.
The result should be return a `Distribution Interval Time` notice. Additionally it should display your Alias and a Fingerprint.

### 5. Connecting (in theory)
1. Connecting to csnhr.nhr.fau.de (This is neccacary, since direct connection to nodes is not possible):
Paste this command in the terminal: `ssh csnhr.nhr.fau.de`
You will receive a message with a key fingerprint. Verify, that this fingerprint matches one of the given ones in the (Hostkey Fingerprints)[https://doc.nhr.fau.de/access/ssh-hostkeys/] in section csnhr.nhr.fau.de.

2. Next we need to connect to a specific cluster. 

(Alternative to 1. & 2.)
you can connect via ProxyJump in 1 step:
`ssh -X -J USERNAME@cahpc.rrze.fau.de USERNAME@CLUSTERNAME`

### 6. Setup port forwarding to a cluster frontend or node (Ignore)





TODO: https://doc.nhr.fau.de/access/ssh-command-line/#template-for-connecting-to-cluster-nodes



# More complicated methods:
### With Templates:
Configure the Template
- The NHR provides a [template](https://doc.nhr.fau.de/access/ssh-command-line/#template-for-connecting-to-hpc-systems). This should be copied and saved as `config.`
- The connection to every computing cluster has a section `User <HPC account>`. Replace all occurrences of `<HPC account>` in the file with the `HCP-Account`-name. This can be found under [HCP-Portal](https://portal.hpc.fau.de/ui/user) `Your accounts` $\longrightarrow$ `Active accounts` $\longrightarrow$ `Account details` $\longrightarrow$ `HPC-Account:`.
- If the name of your private SSH-Key is **not** `id_ed25519_nhr_fau` or if it is not in the `~/.ssh/` folder, make sure to set your private SSH-Key location instead of `~/.ssh/id_ed25519_nhr_fau` at the `IdentityFile` occurrences.

TODO: Add screenshots
TODO: Next steps [HCP INFO](https://doc.nhr.fau.de/hpc-portal/#the-user-tab) and [Commandline steps](https://doc.nhr.fau.de/access/ssh-command-line/)




# How the cluster works (very basic understanding)
"All clusters at NHR@FAU use the [batch system Slurm](https://doc.nhr.fau.de/batch-processing/batch_system_slurm/) for resource management and job scheduling.
When logging into an HPC system, you are placed on a login node. From there, you can manage your data, set up your workflow, and prepare and submit jobs."

A **batch-job** consist of resource requirements, max job runtime, setup of environment, commands for applications to run. This is written into the job script.

`sbatch [options] <job_script>`

We will probably use tinyGPU, so we should use `sbatch.tinygpu` instead of `sbatch`.

After submission, sbatch will output a unique job ID


# Definitions for better understanding:
**NHR user** 
= a scientist or researcher affiliated with a German university who utilizes the computing resources and services provided by the National High Performance Computing (NHR) network.

# Important Links:
[AMOS HCP Info](https://docs.google.com/document/d/1SVWRx5LEc78m_fcPTkZtGSMjGfgQ8z95fiqk-WOHG3E/edit?tab=t.0)
[HCP Homepage](https://doc.nhr.fau.de/getting_started/)