# Atlassian.Model.WorkflowPreview
Details of a workflow.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | **string** | The description of the workflow. | [optional] 
**Id** | **string** | The ID of the workflow. | [optional] 
**LoopedTransitionContainerLayout** | [**WorkflowPreviewLayout**](WorkflowPreviewLayout.md) |  | [optional] 
**Name** | **string** | The name of the workflow. | [optional] 
**QueryContext** | [**List&lt;ProjectIssueTypeQueryContext&gt;**](ProjectIssueTypeQueryContext.md) | The project and issue type context for this workflow query. | [optional] 
**Scope** | [**WorkflowPreviewScope**](WorkflowPreviewScope.md) |  | [optional] 
**StartPointLayout** | [**WorkflowPreviewLayout**](WorkflowPreviewLayout.md) |  | [optional] 
**Statuses** | [**List&lt;WorkflowPreviewStatus&gt;**](WorkflowPreviewStatus.md) | The statuses referenced in this workflow. | [optional] 
**Transitions** | [**List&lt;TransitionPreview&gt;**](TransitionPreview.md) | The transitions of the workflow. | [optional] 
**VarVersion** | [**WorkflowDocumentVersionBean**](WorkflowDocumentVersionBean.md) |  | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

