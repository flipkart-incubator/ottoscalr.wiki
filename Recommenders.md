# Overview

Ottoscalr provides a pluggable recommender framework which makes it extensible to additional recommendation algorithms specific to the load patterns and environment in which the workloads operate.

# Framework

This recommender framework defines a recommendation workflow that's executed by the ottoscalr controllers and interfaces to plug in bespoke recommenders. At the core, recommenders should retrospectively look at the utilization metrics for a workload over a configurable time period and recommend a HPA configuration. 

TODO: Add reco workflow diagram

## Metric sources

The framework integrates with standard promql compliant metric sources and provide the data in a simple consumable format to the recommenders. This ensures the recommender implementations needn't be concerned with the querying of metric sources.

### Interpolation

The framework also provides the capabilities to interpolate data where there's data holes or any data that needs splicing. This is particularly useful when there are expected spiky patterns in the data which need not be accounted for in the recommendation generated.

## Recommenders


## Policy Iterators
## Guidelines for recommenders

