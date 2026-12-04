# nf-core/configs: meta-omics SIG Configuration

This profile holds the settings shared by every run of the [nf-core meta-omics special interest group (SIG)](https://nf-co.re/special-interest-groups/meta-omics) on Seqera Platform. The SIG chains several nf-core pipelines on one multi-omics dataset, from read download to annotation. Each pipeline in the chain runs with the same profile.

To use, run the pipeline with `-profile meta_omics`. On Seqera Platform, add `meta_omics` to the launch form's profiles:

```bash
nextflow run nf-core/<pipeline> -profile meta_omics --input samplesheet.csv --outdir s3://<bucket>/<run>
```

The SIG's compute environment on Seqera Platform (AWS Batch, Spot instances, Fusion and Wave) provides the executor, queue, work directory and containers. The profile does not set them, so it only works in a compute environment that does.

## What the profile sets

- `process.resourceLimits`: the largest instance type in the compute environment (32 CPUs, 256 GB, 48 h). A task that asks for more is capped at these values. A site profile takes precedence over the `test` profile's limits, so `-profile test,meta_omics` runs test tasks at their normal resource requests.
- `process.maxRetries = 2`: nf-core pipelines retry a task killed for memory or time once, with its request scaled by `task.attempt`. A second retry gives a third attempt at three times the first request.
- `process.resourceLabels = [project: 'meta-omics-sig']`: AWS tags each job, so cost reports can split the SIG's spend by project once the tag is active for cost allocation.
- `aws.batch.maxSpotAttempts = 3`: since Nextflow 24.10 the default is 0, so a task on a reclaimed Spot instance fails. The profile resubmits it up to three times.

## Pipeline settings

Settings tuned to the SIG's dataset (CPUs and memory per process) are not in this profile. They fit that dataset, not the pipelines' defaults, so the SIG adds them to its own launches with `-c`.

:::note
You need access to the SIG's Seqera Platform workspace to use this profile as intended. Ask in the `#meta-omics` channel of the nf-core Slack.
:::
