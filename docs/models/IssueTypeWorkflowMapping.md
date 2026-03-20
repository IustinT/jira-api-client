# Atlassian.Model.IssueTypeWorkflowMapping
Details about the mapping between an issue type and a workflow.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IssueType** | **string** | The ID of the issue type. Not required if updating the issue type-workflow mapping. | [optional] 
**UpdateDraftIfNeeded** | **bool** | Set to true to create or update the draft of a workflow scheme and update the mapping in the draft, when the workflow scheme cannot be edited. Defaults to &#x60;false&#x60;. Only applicable when updating the workflow-issue types mapping. | [optional] 
**Workflow** | **string** | The name of the workflow. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

