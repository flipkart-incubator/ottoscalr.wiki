## Practices to get the most out of ottoscalr for your organization


**What happens after ottoscalr is deployed on the cluster?** <br>
Once ottoscalr is deployed, it will create policyrecommendations for all the Deployments and ArgoRollouts(if enabled) and generate a target recommendation for the HPA. You can view the created policyrecommendation and the generated recommendation for any deployment by running this kubectl command on your cluster:
``` console
$ kubectl get policyrecommendations.ottoscaler.io <deployment/rollout-name> -n <namespace-name> -oyaml
```
This will only create these policyrecommendations in your cluster and will not create any HPAs untill the deployments are onboarded to ottoscalr.<br>


**How to onboard a deployment to ottoscalr?** <br>
To onboard any deployment, you need to add following annotations on it:
```
ottoscalr.io/max-pods: "<maximum replicas for the HPA>" 
ottoscalr.io/enable-hpa-enforcement: "true"
```
Once these annotations are added, the hpa/scaledobject will be created for this deployment. The applied hpa configurations will be the same as mentioned in the policyrecommendation.

**How to deboard a deployment from ottoscalr?** <br>
To deboard an already onboarded deployment, just remove the `ottoscalr.io/enable-hpa-enforcement` annotation from the deployment. Once this annotation is removed, it will delete the corresponding hpa and scale the deployment to the max replica that was set in the hpa.

**What happens to workloads which already have a HPA/ScaledObject created for them?** <br>
Ottoscalr would only manage workloads without a prior configured autoscaling policy (HPA/ScaledObject). If there are workloads which are already configured with a HPA/ScaledObject (autoscaling policy) then those workloads would be exempted(even after adding the onboarding annotations) until the HPA/ScaledObject is deleted. 



