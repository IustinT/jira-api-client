# Atlassian.Model.JiraWorkflow
Details of a workflow.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Created** | **string** | The creation date of the workflow. | [optional] 
**Description** | **string** | The description of the workflow. | [optional] 
**Id** | **string** | The ID of the workflow. | [optional] 
**IsEditable** | **bool** | Indicates if the workflow can be edited. | [optional] 
**LoopedTransitionContainerLayout** | [**WorkflowLayout**](WorkflowLayout.md) |  | [optional] 
**Name** | **string** | The name of the workflow. | [optional] 
**Scope** | [**WorkflowScope**](WorkflowScope.md) |  | [optional] 
**StartPointLayout** | [**WorkflowLayout**](WorkflowLayout.md) |  | [optional] 
**Statuses** | [**List&lt;WorkflowReferenceStatus&gt;**](WorkflowReferenceStatus.md) | The statuses referenced in this workflow. | [optional] 
**TaskId** | **string** | If there is a current [asynchronous task](#async-operations) operation for this workflow. | [optional] 
**Transitions** | [**List&lt;WorkflowTransitions&gt;**](WorkflowTransitions.md) | The transitions of the workflow. | [optional] 
**Updated** | **string** | The last edited date of the workflow. | [optional] 
**VarVersion** | [**DocumentVersion**](DocumentVersion.md) |  | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

