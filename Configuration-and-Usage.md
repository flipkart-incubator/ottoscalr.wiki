### What are some major configurations to look at before deploying ottoscalr?

* **Image**: [Build](https://github.com/flipkart-incubator/ottoscalr/blob/main/INSTALLATION.md#building-the-image) the image and add the repository and tag in the [values.yaml](https://github.com/flipkart-incubator/ottoscalr/blob/7beece41df72ea96a1b0a0e29b73f302003d50e4/charts/ottoscalr/values.yaml#L7C1-L7C1) for this image to be deployed.
* **Prometheus Url from where cpu utilization data can be scraped**:- You can fetch metrics from one prometheus instance or multiple prometheus instances. Multiple p8s instances should be comma separated and the data from all these sources will be aggregated. Please add your prometheus url(s) [here](https://github.com/flipkart-incubator/ottoscalr/blob/7beece41df72ea96a1b0a0e29b73f302003d50e4/charts/ottoscalr/values.yaml#L87). 

* **Enable Support for Argo Rollouts**:- If you have [argo rollouts](https://argoproj.github.io/rollouts/) as well in your cluster, you need to change this [flag](https://github.com/flipkart-incubator/ottoscalr/blob/7beece41df72ea96a1b0a0e29b73f302003d50e4/charts/ottoscalr/values.yaml#L127C24-L127C24) to true.
* **Enable Support for KEDA ScaledObjects**:- If you already have [KEDA](https://keda.sh/docs/1.5/concepts/scaling-deployments/) deployed on your cluster and want to use Scaledobjects for maintaining HPAs, you need to change this [flag](https://github.com/flipkart-incubator/ottoscalr/blob/7beece41df72ea96a1b0a0e29b73f302003d50e4/charts/ottoscalr/values.yaml#L123) to true.  

Take a look at all the other [configurations](https://github.com/flipkart-incubator/ottoscalr/blob/main/INSTALLATION.md#configuration) as well. The default ones are tested and can be used. You can make changes to some of them based on your setup.

### What are Graded Policies and how to configure them?
Graded Policies have been explained [here](https://github.com/flipkart-incubator/ottoscalr/wiki#graded-policies). You can find the list of policies provided in the [helm chart](https://github.com/flipkart-incubator/ottoscalr/blob/main/charts/ottoscalr/templates/policies.yaml) that will be deployed on the cluster. A policy spec contains these fields:
```
riskIndex - integer value indicating the estimated risk of the policy. This integer value is just used to compare policies against each other.
minReplicaPercentageCut - maximum cut on the minReplicas. A value of 0 indicates no cut and 100% indicates the maximum cut allowed as per optimalReco calculation.
targetUtilization- target value of the cpu utilzation metric for this policy. 
```
The autoscaling policy applied on the HPA iterates through these policies in the increasing order of their riskIndex to reach the target recommendation. 

It is recommended to use the provided policies only. In case you require any modifications, you can manually add/delete a policy accordingly. Please verify the riskIndex and other spec fields after making the changes.

### What is whitelist and blacklist configuration for HPA?
* **Whitelist Mode**: In whitelist mode, the hpa will be created from the policyrecommendations only for the workloads where `ottoscalr.io/enable-hpa-enforcement: "true"` annotation is present. 
* **Blacklist Mode**: In blacklist mode, the hpa will be created for every deployment/rollout except for the ones where `ottoscalr.io/disable-hpa-enforcement: "true"` annotation is present.

**By default, [whitelist mode](https://github.com/flipkart-incubator/ottoscalr/blob/9f3bf65be81ee05f98778e9b99f371297bedbf95/charts/ottoscalr/values.yaml#L122) is enabled. We strongly recommend using the whitelist mode for HPA so that you can manage the workloads being onboarded efficiently.**

### What happens after ottoscalr is deployed on the cluster?
Once ottoscalr is deployed, it will create policyrecommendations for all the Deployments and ArgoRollouts(if enabled) and generate a target recommendation for the HPA. You can view the created policyrecommendation and the generated recommendation for any deployment by running this kubectl command on your cluster:
``` console
$ kubectl get policyrecommendations.ottoscaler.io <deployment/rollout-name> -n <namespace-name> -oyaml
```
This is how a sample created policyrecommendation yaml looks like:
```
apiVersion: ottoscaler.io/v1alpha1
kind: PolicyRecommendation
metadata:
  name: <policyrecommendation-name>
  namespace: <policyrecommendation-namespace>
spec:
  currentHPAConfig:        # Current applied hpa configuration
    max:                   # Max of applied hpa configuration
    min:                   # Min of applied hpa configuration
    targetMetricValue:     # Cpu utilization threshold of applied hpa configuration
  generatedAt:             # Time when this recommendation was last successfully reconciled
  policy:                  # current nearest policy from the list of graded policies
  queuedForExecution:      # Flag to determine if it is currently being reconciled 
  queuedForExecutionAt:    # Time at which this policyrecommendation was last queued for reconciliation
  targetHPAConfig:         # HPA configuration recommended by the Recommender. currentHPAConfig will reach here by iterating through list of graded policies.
    max:                   # Max Replicas recommended by the Recommender
    min:                   # Min Replicas recommended by the Recommender   
    targetMetricValue:     # Cpu utilization threshold recommended by the Recommender
  workload:                # Deployment details for which this policyrecommendation is created.
    apiVersion: 
    kind: <Deployment/Rollout>
    name: <name>
status:
  conditions:
```
**This will only create these policyrecommendations in your cluster and will not create any HPAs untill the deployments are onboarded to ottoscalr**.<br>


### How to onboard a deployment to ottoscalr?
To onboard any deployment, you need to add following annotations on it:
```
ottoscalr.io/max-pods: "<int>" --> Set this to the maximum replicas you want for your workload. 
ottoscalr.io/enable-hpa-enforcement: "true" --> This is required for whitelisting the workload for onboarding.
```

Once these annotations are added, the hpa/scaledobject will be created for this deployment. The applied hpa configurations will be the same as mentioned in the policyrecommendation.

### How to deboard a deployment from ottoscalr?
To deboard an already onboarded deployment, just remove the `ottoscalr.io/enable-hpa-enforcement: "true"` annotation from the deployment. Once this annotation is removed, it will delete the corresponding hpa and scale the deployment to the max replica that was set in the hpa.

### What happens to workloads which already have a HPA/ScaledObject created for them?
Ottoscalr would only manage workloads without a prior configured autoscaling policy (HPA/ScaledObject). If there are workloads which are already configured with a HPA/ScaledObject (autoscaling policy) then those workloads would be exempted(even after adding the onboarding annotations) until the HPA/ScaledObject is deleted. 

### What are all the .status.conditions on the policyrecommendation CRD?
A policyrecommendation has these `.status.conditions` on it:
| Type | Reason | Description |
|-----------|------|----------|
| Initialized | PolicyRecommendationCreated | This condition is added as soon as a policyrecommendation is created |
| TargetRecoAchieved | PolicyRecommendationAtTargetReco,<br> PolicyRecommendationNotAtTargetReco | `PolicyRecommendationAtTargetReco` is when current applied hpa policy is same as the target recommendation by the recommender whereas `PolicyRecommendationNotAtTargetReco` is when current applied hpa policy is at some intermediate graded policy and will need some more iterations to reach the target hpa configurations |
| RecoTaskProgress | RecoTaskInProgress,<br> RecoTaskRecommendationGenerated,<br> RecoTaskErrored | `RecoTaskInProgress` implies that the recommendation is currently being generated, `RecoTaskRecommendationGenerated` implies the recommendation has been generated successfully and `RecoTaskErrored` implies that there is some error in generating recommendation. The error message will tell the exact error log for failure |
| RecoTaskQueued | RecoTaskQueued,<br> RecoTaskExecutionDone | `RecoTaskQueued` implies if the recommendation is currently queued for generating recommendation and `RecoTaskExecutionDone` implies that the execution has been completed and it is out of the queue now.
| HPAEnforced | HPAEnforcementDisabled,<br> HPAIsCreated, <br> UserCreatedHPAAlreadyExists | `HPAEnforcementDisbaled` is when `ottoscalr.io/enable-hpa-enforcement` annotation is not set on the deployment, `HPAIsCreated` implies this workload has been onboarded to ottoscalr and HPA has been created, `UserCreatedHPAAlreadyExists` implies that although this workload has been onboarded to ottoscalr, HPA cannot be created as there is some other HPA already present for this deployment. You need to first delete this already existing HPA. |
| HasBreached | BreachDetected,<br> NoBreachDetected | `BreachDetected` implies that a breach has been detected in the last breach monitor run| 








