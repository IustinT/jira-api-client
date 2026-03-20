# Atlassian.Model.PagedListUserDetailsApplicationUser
A paged list. To access additional details append `[start-index:end-index]` to the expand request. For example, `?expand=sharedUsers[10:40]` returns a list starting at item 10 and finishing at item 40.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**EndIndex** | **int** | The index of the last item returned on the page. | [optional] [readonly] 
**Items** | [**List&lt;UserDetails&gt;**](UserDetails.md) | The list of items. | [optional] [readonly] 
**MaxResults** | **int** | The maximum number of results that could be on the page. | [optional] [readonly] 
**Size** | **int** | The number of items on the page. | [optional] [readonly] 
**StartIndex** | **int** | The index of the first item returned on the page. | [optional] [readonly] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

