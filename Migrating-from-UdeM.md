# Migrating from UdeM to Alliance

<!--toc:start-->
- [Migrating from UdeM to Alliance](#migrating-from-udem-to-alliance)
  - [Machines available](#machines-available)
  - [File structure](#file-structure)
  - [Running Jobs](#running-jobs)
    - [Submitting Jobs](#submitting-jobs)
    - [Monitoring Jobs](#monitoring-jobs)
    - [Interactive jobs](#interactive-jobs)
  - [Python](#python)
    - [Python Versions and Virtual Environments](#python-versions-and-virtual-environments)
    - [Installing packages](#installing-packages)
    - [Typical Python Job](#typical-python-job)
  - [Jupyter Notebooks](#jupyter-notebooks)
<!--toc:end-->

The [Alliance Documentation](https://docs.alliancecan.ca/wiki/Technical_documentation) is a great resource, but can be a bit overwhelming at first.
I took some notes when I migrated from UdeM servers. Hopefully this can serve as a "getting started guide".

## Machines available

There are several machines available. They differ in what services they provide and where they are located.
If you don't know which one to pick, just use [Narval](https://docs.alliancecan.ca/wiki/Narval/en). I highly recommend going through the [SSH Docs page](https://docs.alliancecan.ca/wiki/SSH) to set everything up.

## File structure

Your home directory is not empty when you login for the first time. There is [an entire docs page](https://docs.alliancecan.ca/wiki/Storage_and_file_management) explaining this, but here is a simple breakdown:

- `scratch` is temporary storage. Use it for fast I/O, but move important data somewhere else
- `projects` has subdirectories for each group you are part of. Most data should be stored there.
- `~` (home) has a fairly small capacity, so pretty much only source code and small text files should go directly in there
- `nearline` is for inactive data that won't be accessed for months

## Running Jobs

On the UdeM servers, you were probably used to running your scripts directly from the terminal or inside a screen session.
On Alliance, we submit jobs via [Slurm](https://en.wikipedia.org/wiki/Slurm_Workload_Manager). There is a detailed [docs page](https://docs.alliancecan.ca/wiki/Running_jobs), so I am only including the main info here.

When logging in on alliance, we are on a _login_ node.
Jobs launched with Slurm run on a _compute_ node.
We are not allowed to run jobs on login node.
One exception to this is data download: on some machines, such as Narval, compute nodes don't have network access so download scripts should be run from a login node in a screen or tmux session.

### Submitting Jobs

Jobs can be submitted with the `sbatch job_script.sh` command. `job_script.sh` can be replaced with any bash file you have to submit jobs. Here is an example script:

```bash
#!/bin/bash
#SBATCH --account=def-rdoyon
#SBATCH --time=00:15:00

echo "allo"
```

By default, this would reserve 1 core and 256MB of memory for 15 minutes. The account should be set to whichever _project account_ you want to submit the job from.

Arguments you specify using special `#SBATCH` comments can also be passed as command-line arguments instead. I personally prefer to use the comments when a job script always runs the exact same setup and the arguments when the setup can change. For example:

```bash
sbatch --mem-per-cpu=2G --time=1:0:0 --cpus-per-task=16 job_script.sh
```

This will ask for 16 CPUs with 2Gb of memory each and run for at most 1 hour.

**The amount of resources you ask for will affect how quickly you get them, so don't overdo it!**

Instead of writing output to the terminal, jobs write to a file with the default format `slur-<jobid>.out`.
You can look at this file during or after the job (`tail` and `tail -f` are useful for this).

### Monitoring Jobs

In addition to monitoring the output of your job by `cat`ing or `tail`ing the output file, you can also see their progress with `sq`.

The jobs run on a compute node, so you won't see them with tools like `htop`. To monitor the resource usage, you can run commands on your job's compute node with `srun`.
For example,

```bash
srun --jobid <jobid> --pty bash
```

would open a shell on the same node and

```bash
srun --jobid <jobid> --pty htop
```

would open `htop` directly.

### Interactive jobs

Submitting jobs with `sbatch` is the recommended workflow, but sometimes an interactive job is helpful to debug code quickly.
An interactive job can be requested with `salloc`. It takes all the same arguments as `sbatch`:

```bash
salloc --time=1:0:0 --mem-per-cpu=3G --ntasks=1 --account=def-rdoyon
```

## Python

### Python Versions and Virtual Environments

The alliance team [does not want us to use Anaconda](https://docs.alliancecan.ca/wiki/Anaconda/en), so if you are used to `conda` you will need to do things a bit differently.

The Python version should be enabled by loading the corresponding python module with `module load python/X.Y`. For example, `module load python/3.13` would load Python 3.13.
To view available Python versions, use `module avail python`.
To use the default Python version, use `module load python` without any version.

Once the desired Python version is loaded, you need to load or install packages.
For pretty much any scientific application, you will need to load the SciPy stack (numpy, scipy, matplotlib, ipython, etc.) with `module load scipy-stack`.

To install additional packages, we use virtual environments (similar to conda environments).
First, we must create and activate the environment:

```bash
virtualenv --no-download venv
source venv/bin/activate
```

It's always a good idea to upgrade pip after creating an environment:

```bash
pip install --no-index --upgrade pip
```

To deactivate, simply use the `deactivate` command.

### Installing packages

The Alliance team maintain their own library of pre-built Python packages optimized for their architecture.
Typically, `pip install mypackage` will get `mypackage` from [PyPI](https://pypi.org/).
On alliance machines, the recommended installation method is `pip install --no-index mypackage`.
This will fetch the package from the local "wheels" instead of from PyPI.

To see if a package if available locally, use the [`avail_wheels`](https://docs.alliancecan.ca/wiki/Python#Available_wheels) command.

If a package is not available as a local wheel, [contact the support team](https://docs.alliancecan.ca/wiki/Technical_support) and ask them to add it. They're very responsive!
I the meantime, you can pre-download the wheels from PyPI in a local folder.
For example `pip download --no-deps ultranest -d local-wheels`.
Then install them with `pip install --no-index local-wheels/*`
My [`pyinstall`](https://github.com/vandalt/alliance-helpers/blob/main/bin/pyinstall) script can help with this.

The typical workflow when creating a new environment would be:

1. Create the environment, activate it and upgrade pip
2. Find out if all the packages you need are available locally (e.g. with [`pyinstall`](https://github.com/vandalt/alliance-helpers/blob/main/bin/pyinstall) or with `avail_wheels` directly).
3. If some wheels are missing pre-download them with `pip download --no-deps mypackage1 mypackage2 -d local-wheels`
4. Install the local wheels with `pip install --no-index local-wheels/*`
5. Install the remaining requirements with `pip install --no-index -r requirements.txt` (assuming you have a requirements file)

You can then use this environment in interactive jobs and for testing purposes.
When running jobs, it is recommended to create a new environment in the job.
It's always a good idea to first create an environment in an interactive session to make sure everything works and download missing wheels.

### Typical Python Job

This is a typical Python job. I always put these in an `alliance` subfolder in my projects.
The example below is a flexible job that can run any Python script passed to it after setting up an environment.

```bash
#!/bin/bash
#SBATCH --account=def-rdoyon
#SBATCH --output=alliance/output/slurm-%j.out

# Load the required modules
module load python
module load scipy-stack
module load gcc opencv

# Create the environment
virtualenv --no-download $SLURM_TMPDIR/venv
source $SLURM_TMPDIR/venv/bin/activate
pip install --no-index --upgrade pip

# Install some local package
pip install --no-index ../../xara

# Install missing or outdated wheels that I pre-downloaded
pip install --no-index alliance/local-wheels/stcal-1.15.2-cp311-cp311-linux_x86_64.whl alliance/local-wheels/stdatamodels-4.1.0-py3-none-any.whl alliance/local-wheels/stpipe-0.11.1-py3-none-any.whl

# Install my current project in edit mode
pip install --no-index -e .

# Pass all arguments to Python
python "$@"
```

## Jupyter Notebooks

I have not done this, but there is a [docs page](https://docs.alliancecan.ca/wiki/JupyterHub).
Feel free to edit the wiki and add info.
