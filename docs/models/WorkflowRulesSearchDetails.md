# Atlassian.Model.WorkflowRulesSearchDetails
Details of workflow transition rules.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InvalidRules** | **List&lt;Guid&gt;** | List of workflow rule IDs that do not belong to the workflow or can not be found. | [optional] 
**ValidRules** | [**List&lt;WorkflowTransitionRules&gt;**](WorkflowTransitionRules.md) | List of valid workflow transition rules. | [optional] 
**WorkflowEntityId** | **Guid** | The workflow ID. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

