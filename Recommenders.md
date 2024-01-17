# Overview

Ottoscalr provides a pluggable recommender framework which makes it extensible to additional recommendation algorithms specific to the load patterns and environment in which the workloads operate.

# Framework

This recommender framework defines a recommendation workflow that's executed by the ottoscalr controllers and interfaces to plug in bespoke recommenders. At the core, recommenders should retrospectively (or even adopt techniques to predict future trends) look at the utilization metrics for a workload over a configurable time period and recommend a HPA configuration. 
![recowf](https://github.com/flipkart-incubator/ottoscalr/assets/1975856/7971e27e-f952-43a9-9345-c06541ce08f8)



## Metric sources

The framework integrates with standard promql compliant metric sources and provide the data in a simple consumable format to the recommenders. This ensures the recommender implementations needn't be concerned with the querying of metric sources. 

### Metrics Required
The following metrics should be present in your Promql complaint metrics source for ottoscalr to function:
* **node_namespace_pod_container:container_cpu_usage_seconds_total:sum_irate** -  This is a prometheus [recording rule](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/#recording-rules). The metric calculates the per-second rate of change of the total CPU usage **(container_cpu_usage_seconds_total)** for a specific set of containers identified by their node, namespace, pod, and container labels. The sum function aggregates this rate across all instances that match the specified dimensions.
* **namespace_workload_pod:kube_pod_owner:relabel**: - This is a prometheus recording rule. This metric relabels `owner_name` label to `workload` in **kube_pod_owner** (Information about the Pod's owner) metric. 
* **kube_replicaset_status_ready_replicas** - This metric provides information about the number of replicas (pods) that are currently in a [Ready](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-conditions) state for a given ReplicaSet.
* **kube_replicaset_owner** - This metric provides information about the owner of the replicaset.
* **kube_horizontalpodautoscaler_spec_max_replicas** - This metric provides information about the max replicas set on an HPA.
* **kube_horizontalpodautoscaler_info** - Provides information about a particular HPA.
* **kube_pod_created** - Time when the pod was created.
* **kube_pod_status_ready_time** - Time when the pod became [ready](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-conditions).

### Promql Queries


### Interpolation

The framework also provides the capabilities to interpolate data where there's data holes or any data that needs splicing. This is particularly useful when there are expected spiky patterns in the data which need not be accounted for in the recommendation generated.

## Recommenders

A recommender should recommend a target HPA configuration for a workload. The interface for a recommender is as follows:

```
type Recommender interface {
	Recommend(ctx context.Context, wm WorkloadMeta) (*v1alpha1.HPAConfiguration, error)
}
```

We'll go over the details of how a good recommender is implemented in the "Guidelines for recommenders" section.

## Policy Iterators

Policy Iterator selects a policy from the sorted list of graded policies. Policy iterator looks into the current policy that's applied for a workload and selects the next applicable policy. It's named after the Iterator design pattern. The interface for a policy iterator is as follows:

```
type PolicyIterator interface {
	NextPolicy(ctx context.Context, wm WorkloadMeta) (*Policy, error)
	GetName() string
}
```

## Recommendation Workflow

The recommendation workflow chains a recommender and a set of policy iterators to derive the HPA configuration for a workload.

![recos(4)](https://github.com/flipkart-incubator/ottoscalr/assets/1975856/7c27a6e0-f1ee-4062-ba27-31457b3a18de)


## Guidelines for recommenders

A well implemented recommender would recommend an ideal HPA which would yield best possible savings by optimizing the workload slack and negative workload slack all the while keeping the number of breaches to SLOs to 0 for the entire period of historical data.

### Default Recommender

The default CPU utilization recommender currently bundled with ottoscalr derives the HPA such that the cpu utilization doesn't go beyond a redline threshold considering the ACL for a workload and utilization demand surges. The safety buffer ensured by the HPA by virtue of the utilization threshold should guarantee that any surges to the demand would be absorbed by the current set of pods before the next set of pods (triggered by the scale out event) become ready. The HPA recommended would yield the best savings and slack given the criteria defined. 

The following diagram visualizes the HPA simulation, savings and slack for a sample workload.

![hpareco](https://github.com/flipkart-incubator/ottoscalr/assets/1975856/ea99f3e2-a908-4f6c-9560-2f772a0cecf4)
