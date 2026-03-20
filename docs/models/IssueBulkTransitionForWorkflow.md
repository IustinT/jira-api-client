# Atlassian.Model.IssueBulkTransitionForWorkflow

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IsTransitionsFiltered** | **bool** | Indicates whether all the transitions of this workflow are available in the transitions list or not. | [optional] [readonly] 
**Issues** | **List&lt;string&gt;** | List of issue keys from the request which are associated with this workflow. | [optional] [readonly] 
**Transitions** | [**List&lt;SimplifiedIssueTransition&gt;**](SimplifiedIssueTransition.md) | List of transitions available for issues from the request which are associated with this workflow.   **This list includes only those transitions that are common across the issues in this workflow and do not involve any additional field updates.**  | [optional] [readonly] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

