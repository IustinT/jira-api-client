# Atlassian.Model.MappingsByWorkflow
The status mappings by workflows. Status mappings are required when the new workflow for an issue type doesn't contain all statuses that the old workflow has. Status mappings can be provided by a combination of `statusMappingsByWorkflows` and `statusMappingsByIssueTypeOverride`.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**NewWorkflowId** | **string** | The ID of the new workflow. | 
**OldWorkflowId** | **string** | The ID of the old workflow. | 
**StatusMappings** | [**List&lt;WorkflowAssociationStatusMapping&gt;**](WorkflowAssociationStatusMapping.md) | The list of status mappings. | 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

