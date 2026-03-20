# Atlassian.Model.WorkflowUpdate
The details of the workflows to update.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The ID of this workflow. | 
**Statuses** | [**List&lt;StatusLayoutUpdate&gt;**](StatusLayoutUpdate.md) | The statuses associated with this workflow. | 
**Transitions** | [**List&lt;TransitionUpdateDTO&gt;**](TransitionUpdateDTO.md) | The transitions of this workflow. | 
**VarVersion** | [**DocumentVersion**](DocumentVersion.md) |  | 
**DefaultStatusMappings** | [**List&lt;StatusMigration&gt;**](StatusMigration.md) | The mapping of old to new status ID. | [optional] 
**Description** | **string** | The new description for this workflow. | [optional] 
**LoopedTransitionContainerLayout** | [**WorkflowLayout**](WorkflowLayout.md) |  | [optional] 
**StartPointLayout** | [**WorkflowLayout**](WorkflowLayout.md) |  | [optional] 
**StatusMappings** | [**List&lt;StatusMappingDTO&gt;**](StatusMappingDTO.md) | The mapping of old to new status ID for a specific project and issue type. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

