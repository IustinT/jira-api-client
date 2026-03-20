# Atlassian.Model.IssueTypesWorkflowMapping
Details about the mapping between issue types and a workflow.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DefaultMapping** | **bool** | Whether the workflow is the default workflow for the workflow scheme. | [optional] 
**IssueTypes** | **List&lt;string&gt;** | The list of issue type IDs. | [optional] 
**UpdateDraftIfNeeded** | **bool** | Whether a draft workflow scheme is created or updated when updating an active workflow scheme. The draft is updated with the new workflow-issue types mapping. Defaults to &#x60;false&#x60;. | [optional] 
**Workflow** | **string** | The name of the workflow. Optional if updating the workflow-issue types mapping. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

