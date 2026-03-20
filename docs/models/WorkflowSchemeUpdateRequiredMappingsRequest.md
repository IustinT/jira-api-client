# Atlassian.Model.WorkflowSchemeUpdateRequiredMappingsRequest
The request payload to get the required mappings for updating a workflow scheme.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The ID of the workflow scheme. | 
**WorkflowsForIssueTypes** | [**List&lt;WorkflowSchemeAssociation&gt;**](WorkflowSchemeAssociation.md) | The new workflow to issue type mappings for this workflow scheme. | 
**DefaultWorkflowId** | **string** | The ID of the new default workflow for this workflow scheme. Only used in global-scoped workflow schemes. If it isn&#39;t specified, is set to *Jira Workflow (jira)*. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

