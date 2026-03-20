# Atlassian.Model.ReorderIssueResolutionsRequest
Change the order of issue resolutions.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Ids** | **List&lt;string&gt;** | The list of resolution IDs to be reordered. Cannot contain duplicates nor after ID. | 
**After** | **string** | The ID of the resolution. Required if &#x60;position&#x60; isn&#39;t provided. | [optional] 
**Position** | **string** | The position for issue resolutions to be moved to. Required if &#x60;after&#x60; isn&#39;t provided. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

