# Introduction
Kubernetes offers the capability to autoscale workloads horizontally via the [Horizontal Pod Autoscaler(HPA) ](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/). With horizontal auto scaling workloads can scale down when there is less load. Working alongside [Cluster Autoscaler](https://cloud.google.com/kubernetes-engine/docs/concepts/cluster-autoscaler) in public clouds, this will lead to direct cost savings by reducing the cluster size. In private data centers, this will free up compute resources which can be used by preemptible workloads via [k8s scheduling priorities](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/). While HPA is offered out of the box for workload owners to integrate, tuning the right auto scaling configuration for every workload can be time consuming and error prone. Ottoscalr aims to be a drop-in framework that can continuously tune the autoscaling policy for every workload in the cluster.

# Background

<h1 dir="ltr" style="line-height:1.38;margin-top:20pt;margin-bottom:6pt;" id="docs-internal-guid-e14da33f-7fff-15af-a323-633df5bff71d"><span style="font-size:20pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Motivations for workload specific autoscaling policy&nbsp;</span></h1><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Before we describe the workings of Ottoscalr, it is important to understand the motivations behind having a workload specific autoscaling policy. Or the need to answer the question why can&rsquo;t we set a fixed autoscaling policy for all workloads?&nbsp; To understand this we first dig a bit deeper into how autoscaling in Kubernetes works.&nbsp;</span></p><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:16pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">HPA Primer</span></h2><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#222222;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">In Kubernetes, a </span><a href="https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:#ffffff;font-weight:400;font-style:italic;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">HorizontalPodAutoscaler</span></a><span style="font-size:11pt;font-family:Arial,sans-serif;color:#222222;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> automatically updates a workload resource (such as a Rollout, </span><a href="https://kubernetes.io/docs/concepts/workloads/controllers/deployment/" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Deployment</span></a><span style="font-size:11pt;font-family:Arial,sans-serif;color:#222222;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> or </span><a href="https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">StatefulSet</span></a><span style="font-size:11pt;font-family:Arial,sans-serif;color:#222222;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">), with the aim of automatically scaling the workload to match demand.&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#222222;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The HPA run the below mentioned algorithm periodically&nbsp;</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
desiredReplicas = max(minReplicas, ceil[currentReplicas * ( currentMetricValue / desiredMetricValue )])
--


</div><br /><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Below are the definitions of the custom terminology used:</span></p><br /><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Autoscaling Cycle Lag(ACL)&nbsp;</span></p></li></ul><p dir="ltr" style="line-height:1.2;margin-left: 36pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Defined as the time taken for one complete cycle of autoscaling execution starting from the time a new metric value is created to new pods serving traffic.&nbsp;</span></p><br /><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Metric Ingestion Time (MIT)</span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;</span></p></li></ul><p dir="ltr" style="line-height:1.2;margin-left: 36pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Defined as the time taken for the new metric value to be ingested into the metric source. For eg. cpu utilization data is polled by kubelet&rsquo;s cadvisor every 30s currently.</span></p><br /><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Metric Probe Time (MPT)</span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;</span></p></li></ul><p dir="ltr" style="line-height:1.2;margin-left: 36pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Defined as the time period in which HPA reads the input metric.&nbsp;&nbsp;</span></p><br /><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Stabilization Window Time(SWT)</span></p></li></ul><p dir="ltr" style="line-height:1.2;margin-left: 36pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Defined as the time configured for allowing HPA to stabilize the desired replica values. The important value is the upscaling configuration which can be configured aggressively to single digit seconds.&nbsp;</span></p><br /><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Scheduling Time(ST)</span></p></li></ul><p dir="ltr" style="line-height:1.2;margin-left: 36pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Time taken by the scheduler to schedule the pods on the node. We will assume a happy case scenario where there is abundant capacity in the cluster and scheduling doesn&rsquo;t fail. This is of the order of &lt;250ms(99 percentile).</span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span class="Apple-tab-span" style="white-space:pre;">	</span></span></p><br /><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Containers Creation Time (CT)&nbsp;</span></p></li></ul><p dir="ltr" style="line-height:1.2;margin-left: 36pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Time taken from scheduling to the time containers are created for a pod. The largest time taken in this cycle could be from image layer downloads.</span></p><p dir="ltr" style="line-height:1.2;margin-left: 36pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">This is of the order of &lt;</span><a href="http://10.47.0.246/graph?g0.expr=sort_desc(kube_pod_start_time%20-%20kube_pod_created%20%3E%2010%20)&amp;g0.tab=1&amp;g0.stacked=0&amp;g0.range_input=1h" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">10s(99 percentile</span></a><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">)&nbsp;</span></p><br /><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.2;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Pod Startup Time (PST)</span></p></li></ul><p dir="ltr" style="line-height:1.2;margin-left: 36pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Time taken by the pod to become ready for the first time from the time all the containers are created. For a lot of workloads this is the largest time taking steps in the entire cycle.&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">We categorize these variables into:</span></p><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Constants - </span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">These are just constants configured in the K8s platform. Metric Ingestion Time (MIT), Metric Probe Time (MPT) ,Stabilization Window Time(SWT)</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Platform Constants</span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> - These are variables that the platform would strive to keep constant with increasing scale. Scheduling Time(ST)</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Workload variables - </span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">These are variables that are dependent on the workload and are controlled by the workload owner. Containers Creation Time (CT),Pod Startup Time (PST)</span></p></li></ul><h1 dir="ltr" style="line-height:1.38;margin-top:20pt;margin-bottom:6pt;"><span style="font-size:20pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Glossary Terms</span></h1><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Deployment/Rollout: </span><a href="https://kubernetes.io/docs/concepts/workloads/controllers/deployment/" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Deployments</span></a><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> and </span><a href="https://argoproj.github.io/argo-rollouts/features/specification/" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Argo Rollouts</span></a><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> are referred to synonymously and used interchangeably in this document. Both of these constructs provide the ability to deploy applications to KaaS and to manage their lifecycle.</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Pods: </span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Pods are the lowest unit of deployment which is comprised of a bunch of containers which together work as a unit to provide the application functionality</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">HPA: </span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Horizontal Pod Autoscaler is responsible for automatically scaling a deployment footprint based on the target metric value threshold.</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">ScaledObject: </span><a href="https://keda.sh/docs/2.10/concepts/scaling-deployments/#scaledobject-spec" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">ScaledObject</span></a><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> is a custom resource which enables users to express intent of autoscaling their deployments through multiple triggers.</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Event Scaler: </span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">A scaler supported by the KaaS which allows scaling of workloads to their max benchmarked footprint during the FK level sale events. Using this scaler will ensure that the workloads are scaled upfront just before the sale event to be able to absorb the massive traffic spike that occurs when the sale starts.</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Workload: </span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">All candidate services deployed via deployments/rollouts which need to be autoscaled.&nbsp;</span></p></li></ul><h1 dir="ltr" style="line-height:1.38;margin-top:20pt;margin-bottom:6pt;"><span style="font-size:20pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">References</span></h1><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><a href="https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Horizontal Pod Autoscaling | Kubernetes</span></a><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><a href="https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Pod Priority and Preemption | Kubernetes</span></a></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><a href="https://cloud.google.com/kubernetes-engine/docs/concepts/cluster-autoscaler" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">About cluster autoscaling | Google Kubernetes Engine (GKE)</span></a></p></li><li dir="ltr" style="list-style-type:disc;font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><a href="https://drive.google.com/drive/folders/1HIq-QEZFEDgaYQ9WS8ctMgWiPoRleYUb" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Excalidraw folder for the diagrams</span></a></p></li></ul>Motivations for workload specific autoscaling policy 
Before we describe the workings of Ottoscalr, it is important to understand the motivations behind having a workload specific autoscaling policy. Or the need to answer the question why can’t we set a fixed autoscaling policy for all workloads?  To understand this we first dig a bit deeper into how autoscaling in Kubernetes works. 
HPA Primer
In Kubernetes, a [HorizontalPodAutoscaler](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) automatically updates a workload resource (such as a Rollout, [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) or [StatefulSet](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)), with the aim of automatically scaling the workload to match demand. 

The HPA run the below mentioned algorithm periodically 
desiredReplicas = max(minReplicas, ceil[currentReplicas * ( currentMetricValue / desiredMetricValue )])


There are 2 important parts of an auto scaling configuration:
minReplicas - the minimum no of replicas that HPA should scale the workload to. 
desiredMetricValue - the target value for the metric on which autoscaling is being acted upon. Eg. a target cpu utilization  of 60%. 


The above diagram depicts the typical execution for an autoscaling cycle. As we can see there is a cycle which needs to be executed before the new pods are ready and able to serve traffic. The overall time taken for the cycle is named as Autoscaling Cycle Lag(ACL)

During the ACL window , the traffic on the workload can continue to increase and needs to be served by the current pods. This extra traffic needs to be absorbed by what we define as an Autoscaling Safety Buffer (ASB). 
Autoscaling Safety Buffer(ASB) = ( redlineMetricValue - desiredMetricValue ) * currentReplicas * perPodCapacity


For eg. We take a workload with a pod size of 8 cores and set the desiredMetricValue for cpu utilization based trigger as 60%.We assume that the workload pods redline at 85% avg cpu utilization. At the point when currentReplicas are 100, ASB would be (.85 - .60) * 100 * 8 = 200 cores. 



Autoscaling Cycle Lag(ACL) depends on multiple factors, some of which (image pull time and pod startup latencies) vary from workload to workload. Also, different workloads require different amounts of Autoscaling Safety Buffer depending on the spikes seen in traffic patterns. Hence there is a need to customize autoscaling policy per workload that takes the autoscaling safety buffer and auto scaling cycle lag into account. 

More details on the autoscaling cycle and distinction between platform SLOs and workload specific variables  is captured in the appendix section [Appendix 1 - Diving deeper into Autoscaling Cycle Lag](https://docs.google.com/document/d/1j1voyUjFKA7sQZ7SBwshKC3pSJrA8CdFzYBmg_Kk-1M/edit#heading=h.bki9ae9u4qlr). 

Existing Landscape survey
There are no well known competitors that try to do the same thing. 
[Cast.ai ](https://cast.ai/)- Cast.ai is a popular offering that optimizes cloud bills for k8s in public clouds. But it focuses more on bin packing optimizations and cluster autoscaling rather than autotuning the workload HPA configurations themselves. 

MercadoLibre autoscaler - This is an autoscaler implementation that is similar to what we intend to build. But there is no public documentation and no case studies present. 


Requirements
Actors
Workload Owners: Developers and maintainers of applications which are deployed on KaaS clusters. They develop, benchmark, performance tune and manage the lifecycle of the application deployment. They currently configure the autoscaling policies on their workloads.
Platform Admins: Administrators of the KaaS platform. They maintain and manage the lifecycle of  the KaaS clusters. Along with the infra maintenance, they offer KaaS feature support and are accountable to the platform SLOs 
Functional Goals
Continuous tuning - Continously monitor application metrics like CPU utilization, QPS and autonomously configure/tune the autoscaling policies.
HPA lifecycle - This system should completely own the lifecycle of the HPA policies for all user workloads which have opted in.
Platform Controls - Enable platform owners to have an insight into the performance of this system and tweak the configuration from time to time to control the efficiency of the savings and other breach SLOs. 
Iterative - Iteratively move towards the recommended algo, instead of a single jump to let the policies soak in and minimize breach possibilities.
Default Policy - The platform admin should be able to limit policy recommendations on all/selected workloads to cap them to a platform admin configurable policy.
Bring your own metric store -  Support for PromQL compliant metric sources.
Pluggable Recommenders - Ottoscalr should support pluggable recommendation algorithms. We could evolve with simple statistical algorithms to more advanced ML models in future.
Supported Auto Scaling Triggers and SLOs
Cpu Utilization 
Allow HPA to scale no of replicas based on the avg CPU utilization of the pods. 
Metric Source -  Metric Server scraping pod utilization data from kubelet. 
Platform promise - utilization of pods will not breach the redline utilization(defined as 85%), cpu throttling should not be observed on the workload. This promise holds true when replicaCount < max.
Event Calendar
Allow HPA to scale workload based on events defined in an event calendar. TODO: link event autoscaler doc
Metric Source -  event calendar synced into configmaps.  
Platform promise - no of replicas will be a constant(max) during the duration of an event defined in the calendar
QPS Based 
Allow HPA to scale based on avg qps received per pod. Integrated via the GradeX library. TODO: link gradeX doc.
Metric Source -  GradeX metrics ingested into metric server. 
Platform promise - GradeX will keep the pod at the highest grade until the pods are maxed out. Any pod will not receive more than 75% of per pod qps target. This promise holds true when replicaCount < max.


Custom Metrics Based
Allow HPA to scale based on app specific custom metrics.
Not supported. We believe that CPU and QPS based scaling should suffice most of the use cases. 
QueueDepth Based
Allow HPA to scale based on the depth of a work queue.
Not supported. We believe that CPU and QPS based scaling should suffice most of the use cases. 

OSS goals
OSS grounds up - Ottoscalr will be built as a completely open source platform from the word go. 
No FK dependencies - OttoScalr shouldn’t depend on FK proprietary components/services which will make it difficult to open source.
CloudNative patterns and components - All the components that are part of this system should be built as kubernetes native components using k8s native patterns in order for external OSS developers and K8s cluster maintainers to adopt this project and contribute easily.
Minimize tech stack sprawl - Ottoscalr should minimize the need of external datastores or any other techstacks for managing its state.
Drop in Model - Ottoscale should work in a drop in model into an existing cluster. This means that it should not be run from an external management K8s cluster. 
Usability goals
Abstraction for workload owners - Workload owners should be abstracted from the internal workings of the system and should be able to express the intent through annotations on the deployments. This will ensure that there are no additional k8s resources that they will have to manage.
Observability for workload owners - Workload owners should be able to view the auto scaling policies applied on their workload over a period of time.
NFR Goals
No of workloads - Will need to scale for 5000 workloads per cluster. 
Frequency - Recommendations will need to be recalculated at least once a day. 
Metric Window Size - Should operate on at least 28 days of metrics while calculating the recommendations.
Non Goals
No auto performance tuning of applications running within the pod. 
No auto improvement of pod bootstrap latencies.
No optimization of pod level resource consumption
No vertical scaling of pods to optimize average utilization.
No autoscaling for stateful workloads.
Success Criteria
The working of Ottoscalr framework will be measured by 2 concerns at a workload level: 
Efficiency - Defined as the % of compute hours saved per workload.  
Functional Correctness - Measured by the no of breaches of the SLOs promised. The SLOs promised will depend on the type of auto scaling triggers used.

Solution Approach
The autonomous system would continuously monitor the application metrics (utilization, QPS) and breaches to SLOs to generate HPA policy recommendations and iteratively upgrade the HPA policy to take it closer to the ideal state ensuring that the breaches are minimized. It should also ensure that it responds to triggers such as changes in workload utilization patterns, breaches during BAU and tune the HPA configurations accordingly.
Recommendation Engine Workflow
The recommendation engine applies the below described workflow on each workload. The terms used are defined below:
Current Policy -  current recommendation policy applied on the workload.
CronTick - a timer signal that kicks to make sure that the recommendation workflow is recalculated every CronTick. 
MaturityAge -  min period of time during which the workload should mature in the current policy before being upgraded. This can be different for different workloads. In the initial iteration we will start with a uniform maturityAge for all workloads.
BreachSignal - metric signals indicated a breach to the platform promise for the given autoscaling trigger type. 
DeploymentChanges -  a new deployment to the workload which has potential to change the pod startup times. 
 



Policies
As the recommendation framework keeps rolling forward the policies with aging and rolling back in case of observed breaches, it is paramount that the policies are arranged in a monotonically decreasing order of safety. This means that there should be no ambiguity when comparing 2 policies on which policy is safer for the workload.
A policy consists of 3 variables:
minReplicaPercentageCut - maximum cut on the minReplicas. A value of 0 indicates no cut and 100% indicates the maximum cut allowed as per optimalReco calculation.
targetUtilizationPercentage - target value of the metric. For cpu based scaling this should strive to be at 60%.
riskIndex -  integer value indicating the estimated risk of the policy. This integer value is just used to compare policies against each other. 
We believe that by handcrafting and tweaking only 1 variable at a time these policies can be arranged in the required order. These will be the set of policies supported:

Policy
riskIndex
minReplicaPercentageCut
targetUtilizationPercentage
P_MIN
0
0
20
P_MIN_10_PERCENT
100
10
20
P_MIN_25_PERCENT
200
25
20
P_MIN_50_PERCENT
300
50
20
P_MIN_75_PERCENT
400
75
20
P_MIN_100_PERCENT
500
100
20
P_TARGET_30_PERCENT
600
100
30
P_TARGET_40_PERCENT
700
100
40
P_TARGET_50_PERCENT
800
100
50
P_TARGET_60_PERCENT
900
100
60


Metric sources
Time series metric stores which provide historical views of metrics such as utilization, QPS, breaches etc. These will power the recommenders to recommend HPA policies.
The metric stores should support retention of data for long durations of at least 28 days.
Metric sources should be PromQL compatible. 
Breaches
Breaches are a way to measure the efficacy of an autoscaling policy applied on a workload and also to identify any unforeseen changes to traffic/utilization patterns. Breaches to platform SLOs defined in the [“Supported Auto Scaling Triggers and SLOs”](https://docs.google.com/document/d/1j1voyUjFKA7sQZ7SBwshKC3pSJrA8CdFzYBmg_Kk-1M/edit#heading=h.u5qdu4qnfy3v) will be monitored and the autoscaling policies will be downgraded to fulfill the SLOs. 

Triggers
Since this is a continuous process of recommendations and evaluation of policies based on the effectiveness and breaches to application SLOs. These autoscaling recommendation tasks need to be triggered based on the following criteria:

Periodic trigger: Periodically if there has not been any HPA policy recommendation change since the last n hours.
Breach Monitor: When there are breaches to the breach SLIs of a workload. (eg: safety buffers)
Rollout Cron trigger: When there are changes to a rollout/deployment, the new pod bootstrap latencies are taken into account to generate new policy recommendations.
Platform Policy trigger: 
When there’s a change to the platform admin configured DefaultPolicy
When the list of graded policies sees a new addition, updation of policies
When there’s a change to workload specific default policy override





Recommendation Workflow

The Recommendation Workflow consists of a recommender which generates a recommendation HPA configuration.
Policy Iterators generate intermediary policies which move the HPA toward the recommended HPA config.
Irrespective of the trigger that called for a new recommendation to be generated, the same recommendation workflow is executed.
Recommenders are pluggable recommendation libraries. 
All recommenders implement the same interface. 
This design will make it possible to extend the workflow in future by adding/swapping recommenders in the workflow.
The output of this workflow will be a HPA configuration which is then applied over the workload.


Policy selection strategies

These are the Recommenders and Policy Iterators which will be implemented and will yield the next HPA policy that will be applied on the workload 

Recommenders

Ideal Policy Recommender: This recommender will look at historical trends pertaining to the workload viz. utilization/throughput data and recommend the most ideal policy considering platform goals and workload traffic patterns based on statistical analysis of the data. Will recommend “no-autoscaling” policy for new workloads. 

Policy Iterators

Breach analysis: Analyze breach data and downgrade the recommended policy from current applied policy (Pn) Output: Pn-1
Aging: This will look at the current applied policy (Pn) on the workload and recommends Pn+1 Output: Pn+1
Default policy: Recommends Pd (Default Policy configured at the platform level). Allows for workload specific overrides to the default policy (Pw). Output: if workload override present then Pw ; else Pd

This is explained in more detail in the [Recommendation Workflow LLD](https://docs.google.com/document/d/1j1voyUjFKA7sQZ7SBwshKC3pSJrA8CdFzYBmg_Kk-1M/edit#heading=h.sz6a5184n1x1) section.
Policy Recommendation Store

The policy recommendation store serves as a store for a dual purpose PolicyRecommendation CRs
All the recommended policies for workloads will be stored as custom resources in the kubernetes cluster where the workload resides.
Triggers will also use these CRs as a means to signal the recommendation engine to start generating recommendations for a workload by setting a field queuedForExecution and queuedForExecutionTimestamp

Final ScaledObject for a workload is generated from the policy recommendation CR 
Additional metadata generated by the intermediary policy iterators will be stored in these custom resources along with the final recommended policy generated by the recommendation workflow.
Storage of these policy records is important to power recommenders viz. Aging which looks at current applied autoscaling policy. Further this enables the platform admins and the workload owners to discern the cause of the recommendation. Additional analytics can be generated out of these records.
This data is stored in the kubernetes control plane itself to ensure that there will be no additional datastore needed to be set up when installing this solution making it simpler to adopt as OSS. 
Since there’ll be one Policy CR per workload the number of such custom resources will be limited to the # of workloads in a cluster. 
Technicality: The workload resource will be made the parent of these policy CRs to enable cascading deletion of the CR when the workload is deleted. 
Workload owners will have read only access to this data and only the system would have access to generate these policies. This access control will curtail manual interference into this recommendation process.


Sample Policy CR

apiVersion: ottoscalr/v1
kind: PolicyRecommendation
metadata:
  annotations:
	…
  name: sample-recommendation
  namespace: test-namespace-prod
   ownerReferences:
  -  apiVersion: argoproj.io/v1alpha1
     blockOwnerDeletion: true
     controller: true
     kind: Rollout
     name: <workload-name>
spec:
  workload:
      apiVersion: argoproj.io/v1alpha1
      kind: Rollout
      name: <workload-name>
      
  recommendedPolicy: P0
  recoGeneratedAt: <timestamp>
  recommendedHPAConfiguration: #Final applied configuration
      minPercentageCut: x
      targetUtilization: y
      riskIndex: r 
  targetHPAConfiguration: #generated by the recommender 
Recommender: R1
            recoConfig:
 policyIteratorOutput:
recommender: PI1
policyOutput: P1
recommender: R2
policyOutput: P3
      -    recommender: R3
policyOutput: P0
…
  queuedForExecution: true|false
  queuedForExecutionTimestamp:
  # TODO: queuedForExecutionTriggers




HLD
Flows



LLD
Controllers
Triggers

Triggers are control loops which monitor the source of the triggers and queue the recommendation execution task if the conditions for trigger evaluate to true.
Since the triggers are fired based on the source data which is not part of the trigger itself, if the trigger fails to fire the control loop ensures that the trigger condition is evaluated again the next time causing it to fire eventually.



Recommendation Workflow controller 

The recommendation workflow controller keeps watching PolicyRecommendation for any recommendation tasks queued for execution and generates recommendations by invoking the Recommendation Workflow. The final output will be captured in PolicyRecommendation CR corresponding to the workload.

Similar to any other k8s controllers the goals of task execution controller will be:

Only one concurrent task corresponding to a workload will be executed at any time. 
If there are multiple tasks queued for execution for a workload, then the Recommendation Workflow will be executed exactly once.
The controller should support concurrent execution of tasks corresponding to different workloads. The amount of concurrency should be configurable.


Ref: 
https://pkg.go.dev/k8s.io/client-go/util/workqueue
https://github.com/kubernetes/client-go/blob/master/util/workqueue/queue.go

Recommendation Workflow


type HPAConfig struct {
    min int,
    targetUtilization int,
}

type Policy struct {
    riskIndex int,
    minReplicaPercCut int,
    targetUtilization int, 
}

// initialize recommenders, policyIterators, policyWriter 
policy = nil
recoConfig = nil
// if workload size is less than or equal to 3, then don’t execute 
// execute the chained workflow
For each pi in policyIterators
       outputPolicy, err = pi.Recommend(workloadMetadata)
       // If err do error handling
       // feeding the outputPolicy and outputRecoConfig to the next step
       If outputPolicy != nil
           policy = min(policy, outputPolicy) // compare policy.riskIndex and outputPolicy.riskIndex

outputRecoConfig, err = recommender.Recommend(workloadMetadata)
If outputRecoConfig != nil 
   // translate policy to HPA Config before comparing  
  hpaConfig = min(outputRecoConfig, policy) // compare policy.riskIndex and riskIndex derived for outputRecoConfig

// write the final outputPolicy, outputRecoConfig to PolicyRecommendation CR
If policy != nil
   policyWriter.update(hpaConfig, workloadMetadata)


Policy Iterators

Policy Iterators must implement the following interface

type PolicyIterator interface {
   NextPolicy(wm *workloadMetadata) (*Policy, error)
}


Pluggable Recommenders

All recommenders must implement the following interface

type Recommender interface {
   Recommend(wm *workloadMetadata) (*HPAConfig, error)
}


Each recommender should recommend a HPA configuration (min, target metric threshold)
The recommender recommends a HPA config (comprised of min, max, targetUtilization) based on some workload specific metrics.
A recommender should be initialized with the data sources and fetch the data from those based on the workload metadata. This data alone should help with the generation of recommendation.

Ideal Policy Recommender
Workload Slack
The difference between the workload resource limits and the actual resource usage.
Goals

This recommender would recommend an ideal policy which would yield best possible savings by optimizing the workload slack and negative workload slack all the while keeping the number of breaches to SLOs to 0 for the entire period of historical data after cleaning up and interpolation (28 days).

Approach

The v0 implementation of the Ideal Policy Recommender would be based on a statistical model that analyzes historical data consisting of utilization/QPS, traffic spikes, pod bootstrap latencies for a workload and recommends an ideal policy based on the above mentioned goals.
The recommender should clean the data of any outliers viz. sale events, NFRs etc and interpolate for those time periods so that recommendations are based on BAU trends only.
Since the periodic trigger would ensure that the recommendation workflow is executed after every prescribed time interval (let’s say 24h), the recommendation generated by this recommender would be refreshed periodically.




Autoscaler configuration controller

The autoscaler configuration controller watches changes to PolicyRecommendation CRs and translates them to autoscaler configuration and creates/updates ScaledObject for the workloads.
This controller would only manage the cpu/QPS triggers into the final ScaledObject for a workload. All other triggers would be managed either by users or by controllers outside the purview of this recommendation system.



Deployment diagram

Sequence diagrams

Rollout creation/updation/deletion



Breach monitoring





Periodic execution


Platform Policy Trigger




Successful recommendation workflow execution

Failed recommendation workflow execution

The control loop ensures that the flow recovers post any failures. If the recommendation workflow process itself crashes then the next instance of the process would start by fetching queued incomplete tasks and restart the execution.









Q & A/ Alternative choices
Why doesn’t the recommender use its own persistent store to store the output of its recommendations?
Deployment of a separate persistent store makes the adoption of this framework harder in the OSS community. Our goal is to create a drop in framework and reduce the number of tech stacks that we need to deploy and manage. Moreover, the number of records that we need to maintain is equal to the number of workloads in the clusters(<5000) which can be easily managed via K8s custom resources. Modeling the entire workflow as a combination of control loops is K8s native way of implementing these flows and becomes easier to implement when the total number of such executions is limited. 

Why not use a persistent queue as an implementation for the recommendation job queue for post-failure recovery?
See the explanation above reducing tech stack sprawl above. Also the recovery can be done by managing the execution state in the PolicyRecommendation custom resource itself.  

Why do we use chained stateless recommenders vs a SEDA execution workflow?  
Since all the recommendation steps are stateless and idempotent, we did not want to complicate the implementation by doing additional state management and message passing semantics. Also all the recommendation steps should not be computationally too heavy to require optimization by persisting the output after each recommender execution. 

Why not use an external Job execution framework for implementing recommendation triggers? 
The overall number of job executions is limited(order of workloads). It is simpler to trigger the job via control loops.   

Why not use K8s cron Jobs to implement cron triggers? 
It is simpler to implement this as control loops. Also this is a more robust implementation as the eventually consistent semantics of a control loop are more reliable than implementing at least once semantics in a K8s cron job. 

Why do we deploy Ottoscalr in each workload cluster and not a single deployment in the meta cluster? 
As part of the OSS goals, we want Ottoscalr to be a drop-in framework. Running it in a meta cluster would hinder this goal. 



Appendices
Appendix 1 - Diving deeper into Autoscaling Cycle Lag


The above diagram depicts the typical execution for an autoscaling cycle. As we can see there is a cycle which needs to be executed before the new pods are ready and able to serve traffic.  The overall time taken for the cycle is named as Autoscaling Cycle Lag(ACL) where 

Autoscaling Cycle Lag(ACL) = Metric IngestionTime(MIT) + Metric Probe Time(MPT) + Stabilization Window Time(SWT) + Scheduling Time(ST) +               Containers Creation Time (CT) + Pod Startup Time(PST) 



Below are the definitions of the custom terminology used:

Autoscaling Cycle Lag(ACL) 
Defined as the time taken for one complete cycle of autoscaling execution starting from the time a new metric value is created to new pods serving traffic. 

Metric Ingestion Time (MIT) 
Defined as the time taken for the new metric value to be ingested into the metric source. For eg. cpu utilization data is polled by kubelet’s cadvisor every 30s currently.

Metric Probe Time (MPT) 
Defined as the time period in which HPA reads the input metric.  

Stabilization Window Time(SWT)
Defined as the time configured for allowing HPA to stabilize the desired replica values. The important value is the upscaling configuration which can be configured aggressively to single digit seconds. 

Scheduling Time(ST)
Time taken by the scheduler to schedule the pods on the node. We will assume a happy case scenario where there is abundant capacity in the cluster and scheduling doesn’t fail. This is of the order of <250ms(99 percentile).	

Containers Creation Time (CT) 
Time taken from scheduling to the time containers are created for a pod. The largest time taken in this cycle could be from image layer downloads.
This is of the order of <[10s(99 percentile](http://10.47.0.246/graph?g0.expr=sort_desc(kube_pod_start_time%20-%20kube_pod_created%20%3E%2010%20)&g0.tab=1&g0.stacked=0&g0.range_input=1h)) 

Pod Startup Time (PST)
Time taken by the pod to become ready for the first time from the time all the containers are created. For a lot of workloads this is the largest time taking steps in the entire cycle. 

We categorize these variables into:
Constants - These are just constants configured in the K8s platform. Metric Ingestion Time (MIT), Metric Probe Time (MPT) ,Stabilization Window Time(SWT)
Platform Constants - These are variables that the platform would strive to keep constant with increasing scale. Scheduling Time(ST)
Workload variables - These are variables that are dependent on the workload and are controlled by the workload owner. Containers Creation Time (CT),Pod Startup Time (PST)
Glossary Terms
Deployment/Rollout: [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) and [Argo Rollouts](https://argoproj.github.io/argo-rollouts/features/specification/) are referred to synonymously and used interchangeably in this document. Both of these constructs provide the ability to deploy applications to KaaS and to manage their lifecycle.
Pods: Pods are the lowest unit of deployment which is comprised of a bunch of containers which together work as a unit to provide the application functionality
HPA: Horizontal Pod Autoscaler is responsible for automatically scaling a deployment footprint based on the target metric value threshold.
ScaledObject: [ScaledObject](https://keda.sh/docs/2.10/concepts/scaling-deployments/#scaledobject-spec) is a custom resource which enables users to express intent of autoscaling their deployments through multiple triggers.
Event Scaler: A scaler supported by the KaaS which allows scaling of workloads to their max benchmarked footprint during the FK level sale events. Using this scaler will ensure that the workloads are scaled upfront just before the sale event to be able to absorb the massive traffic spike that occurs when the sale starts.
Workload: All candidate services deployed via deployments/rollouts which need to be autoscaled. 
References
[Horizontal Pod Autoscaling | Kubernetes](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) 
[Pod Priority and Preemption | Kubernetes](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/)
[About cluster autoscaling | Google Kubernetes Engine (GKE)](https://cloud.google.com/kubernetes-engine/docs/concepts/cluster-autoscaler)
[Excalidraw folder for the diagrams](https://drive.google.com/drive/folders/1HIq-QEZFEDgaYQ9WS8ctMgWiPoRleYUb)





# Concepts

TBA

# Design

TBA

