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

## Why does the recommended HPA autoscaling policy has minReplicas == maxReplicas and cpu utilization as 5?
If the cpu utilization based recommender is not able to generate any recommendation which is not causing [breaches](https://github.com/flipkart-incubator/ottoscalr/wiki#breaches), this is the no operation policy that is applied for the HPA indicating that it is better that no autoscaling should be happening in such case. 

**This mostly happens in case of very spiky cpu utilization data.** 