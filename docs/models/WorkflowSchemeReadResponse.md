# Atlassian.Model.WorkflowSchemeReadResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The ID of the workflow scheme. | 
**Name** | **string** | The name of the workflow scheme. | 
**Scope** | [**WorkflowScope**](WorkflowScope.md) |  | 
**VarVersion** | [**DocumentVersion**](DocumentVersion.md) |  | 
**WorkflowsForIssueTypes** | [**List&lt;WorkflowMetadataAndIssueTypeRestModel&gt;**](WorkflowMetadataAndIssueTypeRestModel.md) | Mappings from workflows to issue types. | 
**DefaultWorkflow** | [**WorkflowMetadataRestModel**](WorkflowMetadataRestModel.md) |  | [optional] 
**Description** | **string** | The description of the workflow scheme. | [optional] 
**TaskId** | **string** | Indicates if there&#39;s an [asynchronous task](#async-operations) for this workflow scheme. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

