# nf-core/configs: DaiSyBio

To use the DaiSyBio profile, run a nf-core pipeline with `-profile daisybio,<singularity/apptainer/conda/mamba>`.

This will automatically download and apply ['daisybio.config'](../conf/daisybio.config) as a nextflow config file.

The config file will set slurm as a scheduler for the compute cluster, define max resources, and specify cache locations for singularity, apptainer, conda, and iGenomes.
Pipeline-specific parameters still need to be configured manually.

Prefer `apptainer` over `singularity` where possible, especially for large images: `singularity` runs unprivileged on this cluster and extracts each image on every task, which gets slower as images get bigger.

## Keep work directories

Work directories will be kept at `/nfs/scratch/nf-core_work/` in a directory named after the full path of the launch directory ("." separated). They are automatically removed after a successful pipeline run. To keep the intermediate files, e.g. for using the `-resume` function, add `keep_work` as a profile: `-profile daisybio,<singularity/apptainer/conda/mamba>,keep_work`.

## GPU support

If you need GPU access, add `gpu` to the profile list: `-profile daisybio,<singularity/apptainer/conda/mamba>,gpu`.
This will submit all processes labeled with `process_gpu` to our GPU queue.
If you are using an nf-core pipeline, processes with GPU support should be already labeled correctly.
If you are using a custom pipeline, you need to add the label to the process definition:

```
process YOURGPUPROCESS {
    label 'process_gpu'
    # ...
}
```

## Job arrays

For pipelines with many small, same-shaped tasks, add `array` to the profile list: `-profile daisybio,<singularity/apptainer/conda/mamba>,array`.

This batches up to 10 tasks of the same process into a single Slurm job array, reducing load on the scheduler, see Nextflow's [`array` directive docs](https://docs.seqera.io/nextflow/reference/process/directives/array). A failed task is retried individually, not as part of an array.

## Local scratch

By default, task work directories live on NFS at `/nfs/scratch/nf-core_work/`. To stage a task's work directory on the compute node's local disk instead, add `localscratch` to the profile list: `-profile daisybio,<singularity/apptainer/conda/mamba>,localscratch`.

This moves a task's intermediate and temporary files off NFS onto `/localscratch` on the node it runs on, which may speed up I/O-heavy tasks, see Nextflow's [`scratch` directive docs](https://docs.seqera.io/nextflow/reference/process/directives/scratch). The benefit is unclear and workload-dependent, so test it for your specific pipeline rather than assuming it will help. Make sure the node has enough free space in `/localscratch` for your task's data.
