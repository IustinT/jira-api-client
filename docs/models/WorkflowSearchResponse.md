# Atlassian.Model.WorkflowSearchResponse
Page of items, including workflows and related statuses.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IsLast** | **bool** | Whether this is the last page. | [optional] 
**MaxResults** | **int** | The maximum number of items that could be returned. | [optional] 
**NextPage** | **string** | If there is another page of results, the URL of the next page. | [optional] 
**Self** | **string** | The URL of the page. | [optional] 
**StartAt** | **long** | The index of the first item returned. | [optional] 
**Statuses** | [**List&lt;JiraWorkflowStatus&gt;**](JiraWorkflowStatus.md) | List of statuses. | [optional] 
**Total** | **long** | The number of items returned. | [optional] 
**Values** | [**List&lt;JiraWorkflow&gt;**](JiraWorkflow.md) | List of workflows. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

