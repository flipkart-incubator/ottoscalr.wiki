Welcome to the ottoscalr wiki!

# Ottoscalr

Kubernetes offers the capability to autoscale workloads horizontally via the [Horizontal Pod Autoscaler(HPA) ](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/). With horizontal auto scaling workloads can scale down when there is less load. Working alongside [Cluster Autoscaler](https://cloud.google.com/kubernetes-engine/docs/concepts/cluster-autoscaler) in public clouds, this will lead to direct cost savings by reducing the cluster size. In private data centers, this will free up compute resources which can be used by preemptible workloads via [k8s scheduling priorities](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/). While HPA is offered out of the box for workload owners to integrate, tuning the right auto scaling configuration for every workload can be time consuming and error prone. Ottoscalr aims to be a drop-in framework that can continuously tune the autoscaling policy for every workload in the cluster.

# Concepts

## Policy Recommendations

Ottoscalr offers a bunch of capabilities. In its simplest form (without the enforcement enabled) it recommends a HPA configuration (max, min, utilization threshold etc) based on the CPU utilization history (this time period is configurable) of the workloads. The recommendations are captured as a PolicyRecommendation custom resource. PolicyRecommendations are created with the same name as that of the workloads they correspond to and are namespace scoped. Following command helps to list the policy recommendations in a namespace

```kubectl get policyrecommendations.ottoscaler.io -n <namespace>```






# Best Practices

# FAQs
