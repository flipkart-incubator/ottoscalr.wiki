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
* If there is some error in the recommendation workflow. Specific error can be seen by viewing the policyrecommendation's `.status.conditions`. Look at the type `RecoTaskProgress`, it will have reason as `RecoTaskErrored` with the message as the error message.<br>
**This can mostly happen in case of no cpu utilization data, not enough cpu utilization data and no pod ready time data.**

**This is the no operation policy that is applied for the HPA in above cases indicating that it is better that no autoscaling should be happening in such case.** 

## What are some common errors that can be seen for generating recommendation and their reason and how to fix?
| Error | Reason | Fix |
|-----------|------|----------|
|`Error while scraping GetAverageCPUUtilizationByWorkload` | The recommender is unable to fetch the cpu utilization data from your Promql compliant metrics source | Check if the cpu utilization data is present for this workload |
|`Error while getting getMaxPods` | The recommender is unable to get the `ottoscalr.io/max-pods` annotation from the deployment | Check if the `ottoscalr.io/max-pods` annotation is set correctly on this deployment. For example, if you want to set it to 10, you should add `ottoscalr.io/max-pods: "10"` annotation like this. |
| `metric Source doesn't has required number of metrics to generate recommendation` | The recommender is not getting enough cpu utilization datapoints for generating recommendation | Check the set [metricsPercentageThreshold](https://github.com/flipkart-incubator/ottoscalr/blob/9f3bf65be81ee05f98778e9b99f371297bedbf95/charts/ottoscalr/values.yaml#L111C2-L111C2) and [metricWindowsInDays](https://github.com/flipkart-incubator/ottoscalr/blob/9f3bf65be81ee05f98778e9b99f371297bedbf95/charts/ottoscalr/values.yaml#L107). For example, if metricWindowsInDays(Number of days for which metrics should be scraped) is 28 days and metricsPercentageThreshold(minimum percentage of metrics that should be present for generating recommendation) is 25, then there should be atleast 7 days(28*25/100) worth of data present. |
| `Error while getting GetACL.` | The recommender is unable to fetch the pod ready time data from your Promql compliant metrics source | Check if the pod ready time is present for this workload |
| `Error while executing findOptimalTargetUtilization` | There is some error while the recommender is running the recommendation algorithm on the provided data | Please look at the complete error message to find the root cause |
