# nf-core/configs: meta-omics SIG Configuration

This profile holds the settings shared by every run of the [nf-core meta-omics special interest group (SIG)](https://nf-co.re/special-interest-groups/meta-omics) on Seqera Platform. The SIG chains several nf-core pipelines on one multi-omics dataset, from read download to annotation. Each pipeline in the chain runs with the same profile.

To use, run the pipeline with `-profile meta_omics`. On Seqera Platform, add `meta_omics` to the launch form's profiles:

```bash
nextflow run nf-core/<pipeline> -profile meta_omics --input samplesheet.csv --outdir s3://<bucket>/<run>
```

:::note
You need access to the SIG's Seqera Platform workspace to use this profile as intended. Ask in the `#meta-omics` channel of the nf-core Slack.
:::

The SIG's compute environment on Seqera Platform (AWS Batch, Spot instances, Fusion and Wave) provides the executor, queue, work directory and containers. The profile does not set them, so it only works in a compute environment that does.

## What the profile sets

The resource limits, retries, cost allocation tag and Spot resubmission are listed, with the reason for each, in [`meta_omics.config`](../conf/meta_omics.config).

## Pipeline settings

Settings tuned to the SIG's dataset (CPUs and memory per process) are not in this profile. They fit that dataset, not the pipelines' defaults, so the SIG adds them to its own launches with `-c`.
