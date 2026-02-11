# Feature request: Consistent, documented support for `num_workers = 0` (single-node) across resources

<!--
Hi there,

Thank you for opening an issue. Please note that we try to keep the Databricks Provider issue tracker reserved for bug reports and feature requests. For general usage questions, please see: <https://www.terraform.io/community.html>.
-->

## Use-cases

**1. Official docs imply single-node via "driver only" (0 workers), but setting `num_workers = 0` can warn or drift**

Databricks’ own [“Announcing Single-Node Clusters on Databricks”](https://www.databricks.com/blog/2020/10/19/announcing-single-node-clusters-on-databricks.html) describes single-node clusters as a cluster that “will configure the cluster to launch **only a driver node**” and support “single machine workloads.” The [single-node cluster docs](https://docs.databricks.com/clusters/single-node.html) describe the same idea. That naturally leads users to set **`num_workers = 0`** in Terraform (e.g. in `databricks_pipeline` or `databricks_job` cluster blocks) and expect it to “just work” like in the UI and in those docs. In practice, setting only `num_workers = 0` can cause plan drift or platform errors (see **What actually happens** below).

So the **user expectation** is: **any resource that supports a cluster with 0 workers should treat `num_workers = 0` as a first-class, documented way to get a single-node cluster**, consistent with the public docs and UI, without requiring users to discover a separate “singleNode” setting.

**2. The workaround (`spark.databricks.cluster.profile = "singleNode"`) works but is not well documented**

The currently accepted way to get a single-node cluster when using **job clusters** or **pipeline clusters** (where `is_single_node` is not available) is to set in `spark_conf`:

```hcl
spark_conf = {
  "spark.databricks.cluster.profile" = "singleNode"
}
```

(Optionally with `spark.master = "local[*]"` etc. for full parity.) This is implied by the platform behavior (e.g. [databricks/cli#1546](https://github.com/databricks/cli/issues/1546), [community discussion on cluster profile options](https://community.databricks.com/t5/data-engineering/what-are-the-options-for-quot-spark-conf-spark-databricks/td-p/67614)) and is used in the provider’s pipeline logic. However:

- **Job** docs ([docs/resources/job.md](https://github.com/databricks/terraform-provider-databricks/blob/main/docs/resources/job.md)) do not mention single-node clusters or this `spark_conf` pattern.
- **Pipeline** docs ([docs/resources/pipeline.md](https://github.com/databricks/terraform-provider-databricks/blob/main/docs/resources/pipeline.md)) now describe `num_workers = 0` and optionally `spark.databricks.cluster.profile = "singleNode"`, but the relationship between “0 workers” and “singleNode” is not explained in one place across all resources.

So the **user expectation** is: **single-node usage (whether via `num_workers = 0` and/or `spark.databricks.cluster.profile = "singleNode"`) should be clearly documented** for every resource that supports cluster blocks (e.g. `databricks_job`, `databricks_pipeline`), so users don’t have to rely on community issues or source code to learn the workaround.

## Current behavior (verified in code)

- **Pipeline:** The provider **does** send `num_workers: 0` when the user explicitly sets `num_workers = 0` in a `cluster` block. In `pipelines/resource_pipeline.go`, `adjustForceSendFields` (called from both Create and Update) uses `d.GetOkExists("cluster.%d.num_workers")` to detect an explicit 0 and appends `"NumWorkers"` to the cluster’s `ForceSendFields`, so the API receives 0. No `spark_conf` singleNode is required for the value to be sent.
- **Job:** The provider **does** send `num_workers: 0` for job clusters. In `jobs/jobs_api_go_sdk.go`, `updateJobClusterSpec` is called for each task `new_cluster` and each `job_cluster`’s `new_cluster` (from `prepareJobSettingsForCreateGoSdk` and `prepareJobSettingsForUpdateGoSdk`); it calls `clusters.SetForceSendFieldsForCluster(clusterSpec, d)`. In `clusters/resource_cluster.go`, `SetForceSendFieldsForCluster` for `*compute.ClusterSpec` adds `"NumWorkers"` to `ForceSendFields` when `c.Autoscale == nil`, so 0 is sent for fixed-size job clusters.
- **Standalone cluster:** The provider **does** send `num_workers: 0` for fixed-size clusters. On create, `SetForceSendFieldsForCluster(&createClusterRequest, d)` is called with `*compute.CreateCluster`; on update (when not using the resize API), `SetForceSendFieldsForCluster(&cluster, d)` is called with `*compute.EditCluster`. In both cases when `Autoscale == nil`, `"NumWorkers"` is appended to `ForceSendFields`.

So **sending** `num_workers = 0` is already implemented. The remaining problems are **documentation** (single-node / singleNode not documented for jobs; pipeline could be clearer) and **platform requirements** (e.g. job may still require `spark.databricks.cluster.profile = "singleNode"` for the backend to accept 0 workers, which is not documented in the provider).

## Attempted Solutions (user experience before finding workarounds)

- **Pipeline (historical):** In older provider versions, setting only `num_workers = 0` without `spark_conf` could cause drift (see **What actually happens** below). **Workaround** if on an older version: add `spark_conf = { "spark.databricks.cluster.profile" = "singleNode" }`.

- **Job:** Defining a job with `new_cluster { num_workers = 0 }` without the singleNode `spark_conf`. Can fail with **platform** error (provider does send 0; the platform may require SingleNode via `spark_conf`) “NumWorkers could be 0 only for SingleNode clusters” (see [databricks/cli#1546](https://github.com/databricks/cli/issues/1546)).
  **Workaround:** Add the same `spark_conf` with `"spark.databricks.cluster.profile" = "singleNode"` (and optionally `spark.master = "local[*]"`) in the job’s cluster block. This is not documented in the provider’s job docs.

- **Standalone cluster:** For `databricks_cluster`, the docs already recommend `is_single_node = true` and `kind = "CLASSIC_PREVIEW"`; that is clear and works. The gap is **documentation** for job (and clarity for pipeline) cluster blocks.

## What actually happens (pipeline) / With the fix

The provider does **not** emit a literal warning message for `num_workers = 0` (no `AddWarning` or similar in the pipeline code). What users see when they set `num_workers = 0` **without** the fix is **plan/apply drift**: Terraform plan keeps showing a change (e.g. cluster config or `num_workers` updating) because:

1. The provider was not sending `num_workers: 0` (Go SDK omits zero values).
2. The pipeline API then used its default (e.g. autoscaling 1–5).
3. On the next read, state did not match config, so every plan showed a diff.

People often call that a "warning" or "it keeps saying something will change."

**With the fix:** The feature supports `num_workers = 0`: the provider sends it (via `GetOkExists` + `ForceSendFields`). The API receives 0, so on the next read state matches config and the drift goes away.

- **"User can set num_workers=0 but gets the warning"** → Correct: they set it but see an ongoing problem (drift / "something will change" every plan).
- **"The feature properly supports num_workers=0 so that warning is removed"** → Correct: once the fix is in, `num_workers = 0` is honored and that problem is removed.

Precise wording for docs: *Previously, users could set `num_workers = 0` but saw plan drift (or repeated plan changes) because the value was not sent. The feature now properly supports `num_workers = 0`, so that drift is removed.*

## Proposal

1. **Behavior**
   - (Already in place; see **Current behavior**.) **Ask:** document that the provider sends `num_workers: 0` when so configured.
   - Where the platform requires a “SingleNode” designation for 0 workers (e.g. jobs), document that users must set `spark.databricks.cluster.profile = "singleNode"` in the cluster `spark_conf` in those cases.

2. **Documentation**
   - **Job:** In [docs/resources/job.md](https://github.com/databricks/terraform-provider-databricks/blob/main/docs/resources/job.md), add a short “Single-node job cluster” section that:
     - States that single-node (driver only) is achieved with `num_workers = 0`.
     - Documents that the platform may require `spark_conf = { "spark.databricks.cluster.profile" = "singleNode" }` (and optionally `spark.master = "local[*]"`) when using 0 workers, with a minimal example.
   - **Pipeline:** Keep/expand the existing single-node section to clearly state that `num_workers = 0` is the primary way to get single-node and that `spark.databricks.cluster.profile = "singleNode"` is optional for full compatibility.
   - Optionally add a **single-node** topic in the provider docs that links to the [Databricks single-node cluster docs](https://docs.databricks.com/clusters/single-node.html) and the [2020 blog](https://www.databricks.com/blog/2020/10/19/announcing-single-node-clusters-on-databricks.html), and summarizes: `databricks_cluster` → `is_single_node`; job/pipeline cluster blocks → `num_workers = 0` + optional `spark_conf` singleNode.

3. **Example for job** (to appear in job docs):

```hcl
resource "databricks_job" "single_node" {
  name = "Single-node job"

  job_cluster {
    job_cluster_key = "single_node"
    new_cluster {
      spark_version = data.databricks_spark_version.latest_lts.id
      node_type_id  = data.databricks_node_type.smallest.id
      num_workers   = 0
      spark_conf = {
        "spark.databricks.cluster.profile" = "singleNode"
      }
    }
  }

  task {
    task_key        = "main"
    job_cluster_key = "single_node"
    notebook_task {
      # ...
    }
  }
}
```

## References

- [Announcing Single-Node Clusters on Databricks](https://www.databricks.com/blog/2020/10/19/announcing-single-node-clusters-on-databricks.html) – official blog; “driver only” implies 0 workers.
- [Single-node clusters (Databricks docs)](https://docs.databricks.com/clusters/single-node.html) – official product docs.
- [databricks/cli#1546](https://github.com/databricks/cli/issues/1546) – “NumWorkers could be 0 only for SingleNode clusters” when 0 workers without SingleNode.
- [databricks/cli#1896](https://github.com/databricks/cli/issues/1896) – Cannot create cluster with num_workers as 0 (linked to provider).
- [databricks/terraform-provider-databricks#411](https://github.com/databricks/terraform-provider-databricks/issues/411) – [FEATURE] Single Node cluster (historical).
- [Community: options for spark.databricks.cluster.profile](https://community.databricks.com/t5/data-engineering/what-are-the-options-for-quot-spark-conf-spark-databricks/td-p/67614).
