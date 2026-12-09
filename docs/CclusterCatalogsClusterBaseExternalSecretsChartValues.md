# CclusterCatalogsClusterBaseExternalSecretsChartValues

ChartValues are the upstream external-secrets values worth setting per cluster.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**replica_count** | **int** |  | [optional] 
**webhook** | [**Replicas**](Replicas.md) |  | [optional] 
**service_monitor** | [**Toggle**](Toggle.md) |  | [optional] 

## Example

```python
from platform_api_python_client.models.ccluster_catalogs_cluster_base_external_secrets_chart_values import CclusterCatalogsClusterBaseExternalSecretsChartValues

# TODO update the JSON string below
json = "{}"
# create an instance of CclusterCatalogsClusterBaseExternalSecretsChartValues from a JSON string
ccluster_catalogs_cluster_base_external_secrets_chart_values_instance = CclusterCatalogsClusterBaseExternalSecretsChartValues.from_json(json)
# print the JSON string representation of the object
print(CclusterCatalogsClusterBaseExternalSecretsChartValues.to_json())

# convert the object into a dict
ccluster_catalogs_cluster_base_external_secrets_chart_values_dict = ccluster_catalogs_cluster_base_external_secrets_chart_values_instance.to_dict()
# create an instance of CclusterCatalogsClusterBaseExternalSecretsChartValues from a dict
ccluster_catalogs_cluster_base_external_secrets_chart_values_from_dict = CclusterCatalogsClusterBaseExternalSecretsChartValues.from_dict(ccluster_catalogs_cluster_base_external_secrets_chart_values_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


