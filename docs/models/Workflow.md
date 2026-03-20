# Atlassian.Model.Workflow
Details about a workflow.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | **string** | The description of the workflow. | 
**Id** | [**PublishedWorkflowId**](PublishedWorkflowId.md) |  | 
**Created** | **DateTime** | The creation date of the workflow. | [optional] 
**HasDraftWorkflow** | **bool** | Whether the workflow has a draft version. | [optional] 
**IsDefault** | **bool** | Whether this is the default workflow. | [optional] 
**Operations** | [**WorkflowOperations**](WorkflowOperations.md) |  | [optional] 
**Projects** | [**List&lt;ProjectDetails&gt;**](ProjectDetails.md) | The projects the workflow is assigned to, through workflow schemes. | [optional] 
**Schemes** | [**List&lt;WorkflowSchemeIdName&gt;**](WorkflowSchemeIdName.md) | The workflow schemes the workflow is assigned to. | [optional] 
**Statuses** | [**List&lt;WorkflowStatus&gt;**](WorkflowStatus.md) | The statuses of the workflow. | [optional] 
**Transitions** | [**List&lt;Transition&gt;**](Transition.md) | The transitions of the workflow. | [optional] 
**Updated** | **DateTime** | The last edited date of the workflow. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

