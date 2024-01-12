# Overview

Ottoscalr provides a pluggable recommender framework which makes it extensible to additional recommendation algorithms specific to the load patterns and environment in which the workloads operate.

# Framework

This recommender framework defines interfaces and a recommendation workflow that's executed by the ottoscalr controllers. At the core, each recommender should retrospectively look at the utilization metrics for a workload over a configurable time period and recommend a HPA configuration. 

TODO: Add reco workflow diagram

## Metric sources

The framework integrates with standard promql compliant metric sources and provide the data in a simple consumable format to the recommenders. This ensures the recommender implementations needn't be concerned with the querying of metric sources.

### Interpolation
## Recommenders
## Policy Iterators
## Guidelines for recommenders

