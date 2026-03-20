# Atlassian.Model.SearchAndReconcileResults
The result of a JQL search with issues reconsilation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IsLast** | **bool** | Indicates whether this is the last page of the paginated response. | [optional] [readonly] 
**Issues** | [**List&lt;IssueBean&gt;**](IssueBean.md) | The list of issues found by the search or reconsiliation. | [optional] [readonly] 
**Names** | **Dictionary&lt;string, string&gt;** | The ID and name of each field in the search results. | [optional] [readonly] 
**NextPageToken** | **string** | Continuation token to fetch the next page. If this result represents the last or the only page this token will be null. This token will expire in 7 days. | [optional] [readonly] 
**Schema** | [**Dictionary&lt;string, JsonTypeBean&gt;**](JsonTypeBean.md) | The schema describing the field types in the search results. | [optional] [readonly] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

