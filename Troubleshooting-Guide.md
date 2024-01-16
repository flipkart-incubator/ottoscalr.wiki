## How to view the recommended HPA autoscaling policy by the ottoscalr?
To view the recommended HPA autoscaling policy for a particular deployment, run this:
```console
$ kubectl get policyrecommendations.ottoscaler.io <deployment-name> -n <namespace-name> -oyaml
```
The HPA autoscaling policy can be seen in `.spec.targetHPAConfig`.

## How to view the HPA created by ottoscalr?
To view the HPA created by ottoscalr in a particular namespace, run this:
```console
$ kubectl get horizontalpodautoscalers -n <namespace-name> -l created-by=ottoscalr
```

## Why there is no HPA created for my deployment after deploying ottoscalr?
Follow [this](https://github.com/flipkart-incubator/ottoscalr/wiki/Configuration-and-Usage#how-to-onboard-a-deployment-to-ottoscalr) to onboard your deployment to ottoscalr. The HPA will be created after this.

## Why does the recommended HPA autoscaling policy has minReplicas == maxReplicas and cpu utilization threshold as 5?
This can happen under certain conditions:
* If the cpu utilization based recommender is not able to generate any recommendation which is not causing [breaches](https://github.com/flipkart-incubator/ottoscalr/wiki#breaches).<br>
**This mostly happens in case of very spiky cpu utilization data.** 
* If there is some error in the recommendation workflow. Specific error can be seen by viewing the policyrecommendation's `.status.conditions`. Look at the type `RecoTaskProgress`, it will have reason as `RecoTaskErrored` with the message as the error message.

**This is the no operation policy that is applied for the HPA in above cases indicating that it is better that no autoscaling should be happening in such case.** 

## Why 