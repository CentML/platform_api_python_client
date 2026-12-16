# GetClusterResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**cluster_name** | **str** |  | 
**display_name** | **str** |  | 
**region** | **str** |  | [optional] 
**deployment_creation_disabled** | **bool** |  | [optional] [default to False]
**managed_by_ccluster** | **bool** |  | 
**rdma_enabled** | **bool** | The cluster is set up for GPU Direct RDMA. Device availability may vary. | 
**gpu_dra_enabled** | **bool** | The cluster supports GPU DRA. With RDMA enabled, compatible hardware and charts can claim RDMA devices per GPU instead of per worker. | 

## Example

```python
from platform_api_python_client.models.get_cluster_response import GetClusterResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GetClusterResponse from a JSON string
get_cluster_response_instance = GetClusterResponse.from_json(json)
# print the JSON string representation of the object
print(GetClusterResponse.to_json())

# convert the object into a dict
get_cluster_response_dict = get_cluster_response_instance.to_dict()
# create an instance of GetClusterResponse from a dict
get_cluster_response_from_dict = GetClusterResponse.from_dict(get_cluster_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


