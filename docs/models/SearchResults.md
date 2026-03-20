# Atlassian.Model.SearchResults
The result of a JQL search.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Expand** | **string** | Expand options that include additional search result details in the response. | [optional] [readonly] 
**Issues** | [**List&lt;IssueBean&gt;**](IssueBean.md) | The list of issues found by the search. | [optional] [readonly] 
**MaxResults** | **int** | The maximum number of results that could be on the page. | [optional] [readonly] 
**Names** | **Dictionary&lt;string, string&gt;** | The ID and name of each field in the search results. | [optional] [readonly] 
**Schema** | [**Dictionary&lt;string, JsonTypeBean&gt;**](JsonTypeBean.md) | The schema describing the field types in the search results. | [optional] [readonly] 
**StartAt** | **int** | The index of the first item returned on the page. | [optional] [readonly] 
**Total** | **int** | The number of results on the page. | [optional] [readonly] 
**WarningMessages** | **List&lt;string&gt;** | Any warnings related to the JQL query. | [optional] [readonly] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

