---
page_title: "Single-node clusters"
---

# Single-node clusters

Single-node clusters run only a driver node (no worker nodes) and are suitable for small, non-distributed workloads. Databricks documents this in [Single-node clusters](https://docs.databricks.com/clusters/single-node.html) and the [Announcing Single-Node Clusters on Databricks](https://www.databricks.com/blog/2020/10/19/announcing-single-node-clusters-on-databricks.html) blog.

How you configure a single-node cluster in Terraform depends on the resource:

| Resource | How to configure single-node |
|----------|------------------------------|
| [databricks_cluster](../resources/cluster.md) | Set `is_single_node = true` and `kind = "CLASSIC_PREVIEW"`. See the cluster docs for the full example. |
| [databricks_job](../resources/job.md) (job cluster or task `new_cluster`) | Set `num_workers = 0` in the cluster block. The platform may require `spark_conf = { "spark.databricks.cluster.profile" = "singleNode" }`; optionally add `spark.master = "local[*]"`. See [Single-node job cluster](../resources/job.md#single-node-job-cluster). |
| [databricks_pipeline](../resources/pipeline.md) | Set `num_workers = 0` in the `cluster` block. Optionally set `spark_conf` with `spark.databricks.cluster.profile = "singleNode"` for full compatibility. See the pipeline docs. |

The provider sends `num_workers = 0` when you set it in job and pipeline cluster blocks, so no extra workaround is required for the value to be sent. If the backend returns an error that 0 workers are only allowed for SingleNode clusters, add the `spark_conf` above.
