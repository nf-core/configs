# nf-core/configs: Myriad Configuration

All nf-core pipelines have been successfully configured for use on UCL's [Myriad cluster](https://www.rc.ucl.ac.uk/docs/Clusters/Myriad/), on its Slurm scheduler.

> [!NOTE]
> UCL is moving all of Myriad from SGE to Slurm ("Myriad-ng") in December 2026. This profile is for the Slurm side: log in to `myriad-ng.rc.ucl.ac.uk`. On the old SGE side, add `--custom_config_version 8deafa6379a82e05979e445f40c43197d9155085` to your command to use the previous, SGE version of this profile.

## Using Nextflow on Myriad

Before running an nf-core pipeline you will need to set up Java and Nextflow.

### Java

Nextflow needs Java 17 or later. Myriad-ng's software stack includes OpenJDK, so load it as a module (`module avail openjdk` lists the versions):

```bash
module load openjdk/21.0.3_9/gcc-12.3.0-kx7sucd
```

To have Java available every time you log in, add the same line to your `~/.bashrc`.

### Apptainer

Apptainer is installed system-wide on Myriad-ng, so there is nothing to install or load. The profile uses it to run each pipeline step in a container.

### Install Nextflow

```bash
mkdir -p ~/bin && cd ~/bin
curl -s https://get.nextflow.io | bash
```

Then make sure `~/bin` is on your `PATH`, by placing the following line in your `~/.bash_profile`:

```bash
export PATH=$PATH:$HOME/bin
```

To use a particular Nextflow version, set `NXF_VER` (e.g. `export NXF_VER=26.10.7`); check the latest release at <https://github.com/nextflow-io/nextflow/releases>.

## Running an nf-core pipeline

To run the pipeline, make sure to add `-profile ucl_myriad`. This will download and launch the [`ucl_myriad.config`](../conf/ucl_myriad.config), which submits each step of the pipeline as a Slurm job and runs it with Apptainer.

```bash
nextflow run nf-core/your-pipeline -profile ucl_myriad --outdir your/output/directory
```

You can check your set up is correct by using `-profile test` before running the pipeline with your own data.

```bash
nextflow run nf-core/your-pipeline -profile test,ucl_myriad --outdir your/output/directory
```

Nextflow itself uses little CPU, but it runs until the whole pipeline has finished. Run it in the background (`-bg`), or as a single-core job, which can run for up to 72 hours. If it stops, run the same command again with `-resume`; finished steps are kept.

```bash
#!/bin/bash -l
#SBATCH --qos=1cpu72h
#SBATCH --time=72:00:00
#SBATCH --mem=8G

module load openjdk/21.0.3_9/gcc-12.3.0-kx7sucd
nextflow run nf-core/your-pipeline -profile ucl_myriad --outdir your/output/directory -resume
```

## What the profile sets

- Each step is a Slurm job in the `myriad` partition. Myriad has no default QOS, so each job gets one: `1cpu72h` for single-core jobs, `highcpu48h` for multi-core jobs. Each also gets 10 GB of local `$TMPDIR` (`--gres=tmpfs:10G`); Slurm otherwise gives 100 MiB.
- Steps are capped at 36 cores, 1483 GB (the high-memory B nodes; standard D nodes have 160 GB) and 48 hours, the `highcpu48h` limit.
- Steps that request a GPU (an `accelerator`) go to the `gpu` partition with the `freegpu` QOS, with the number of GPUs they request (one by default) and 20 GB of `$TMPDIR`. Apptainer gets `--nv` so the container can use them.
- Apptainer binds your home directory and the launch directory.

## Running on GPUs

nf-core pipelines that support GPUs request one for their GPU steps when you add the `gpu` profile:

```bash
nextflow run nf-core/your-pipeline -profile ucl_myriad,gpu --outdir your/output/directory
```

The general-access GPU nodes on Myriad have V100 (type E, 2 per node) or A100 40G (type L, 4 per node) GPUs. By default a job can land on either. To choose one, add `--myriad_gpu_type v100` or `--myriad_gpu_type a100`. A process that sets its own accelerator type, such as `accelerator 1, type: 'a100'`, overrides this. Other types stop the run with an error.
