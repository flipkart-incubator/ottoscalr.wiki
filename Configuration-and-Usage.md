## Practices to get the most out of ottoscalr for your organization

### What are some major configurations to look at before deploying ottoscalr?

* **Image**: [Build](https://github.com/flipkart-incubator/ottoscalr/blob/main/INSTALLATION.md#building-the-image) the image and add the repository and tag in the [values.yaml](https://github.com/flipkart-incubator/ottoscalr/blob/7beece41df72ea96a1b0a0e29b73f302003d50e4/charts/ottoscalr/values.yaml#L7C1-L7C1) for this image to be deployed. 

* **Enable Support for Argo Rollouts**:- If you have argo rollouts as well in your cluster, you need to change this [flag](https://github.com/flipkart-incubator/ottoscalr/blob/7beece41df72ea96a1b0a0e29b73f302003d50e4/charts/ottoscalr/values.yaml#L127C24-L127C24) to true.
* **Enable Support for KEDA ScaledObjects**:- If you already have KEDA deployed on your cluster and want to use Scaledobjects for maintaining HPAs, you need to change this [flag](https://github.com/flipkart-incubator/ottoscalr/blob/7beece41df72ea96a1b0a0e29b73f302003d50e4/charts/ottoscalr/values.yaml#L123) to true.  
* **Provide Prometheus Url from where utilization data can be scrapped**:- You can fetch metrics from one prometheus instance or multiple prometheus instances. Multiple p8s instances should be comma separated and the data from all these sources will be aggregated. Please add your prometheus url(s) [here](https://github.com/flipkart-incubator/ottoscalr/blob/7beece41df72ea96a1b0a0e29b73f302003d50e4/charts/ottoscalr/values.yaml#L87).

Please look at all the other [configurations](https://github.com/flipkart-incubator/ottoscalr/blob/main/INSTALLATION.md#configuration) as well. The default ones are tested and will be good enough to use. You can make changes to some of them based on your setup.

### What are Graded Policies and how to configure them?
Graded Policies have been explained [here](https://github.com/flipkart-incubator/ottoscalr/wiki#graded-policies). You can find the list of policies provided in the [helm chart](https://github.com/flipkart-incubator/ottoscalr/blob/main/charts/ottoscalr/templates/policies.yaml) that will be deployed on the cluster. A policy spec contains these fields:
```
riskIndex - integer value indicating the estimated risk of the policy. This integer value is just used to compare policies against each other.
minReplicaPercentageCut - maximum cut on the minReplicas. A value of 0 indicates no cut and 100% indicates the maximum cut allowed as per optimalReco calculation.
targetUtilization- target value of the cpu utilzation metric for this policy. 
```
The autoscaling policy applied on the HPA iterates through these policies in the increasing order of their riskIndex to reach the target recommendation. 

It is recommended to use the provided policies only. In case you require any modifications, you can manually add/delete policy accordingly. Please verify the riskIndex and other spec fields after making the changes.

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
    max: 68                # Max Replicas recommended by the Recommender
    min: 12                # Min Replicas recommended by the Recommender   
    targetMetricValue: 39  # Cpu utilization threshold recommended by the Recommender
  workload:                # Deployment details for which this policyrecommendation is created.
    apiVersion: 
    kind: <Deployment/Rollout>
    name: <name>
status:
  conditions:
```
This will only create these policyrecommendations in your cluster and will not create any HPAs untill the deployments are onboarded to ottoscalr.<br>


### How to onboard a deployment to ottoscalr?
To onboard any deployment, you need to add following annotations on it:
```
ottoscalr.io/max-pods: "<maximum replicas for the HPA>" 
ottoscalr.io/enable-hpa-enforcement: "true"
```
Once these annotations are added, the hpa/scaledobject will be created for this deployment. The applied hpa configurations will be the same as mentioned in the policyrecommendation.

### How to deboard a deployment from ottoscalr?
To deboard an already onboarded deployment, just remove the `ottoscalr.io/enable-hpa-enforcement` annotation from the deployment. Once this annotation is removed, it will delete the corresponding hpa and scale the deployment to the max replica that was set in the hpa.

### What happens to workloads which already have a HPA/ScaledObject created for them?
Ottoscalr would only manage workloads without a prior configured autoscaling policy (HPA/ScaledObject). If there are workloads which are already configured with a HPA/ScaledObject (autoscaling policy) then those workloads would be exempted(even after adding the onboarding annotations) until the HPA/ScaledObject is deleted. 

### What are all the .status.conditions on the policyrecommendation CRD?





