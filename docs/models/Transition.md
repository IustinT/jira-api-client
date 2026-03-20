# Atlassian.Model.Transition
Details of a workflow transition.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | **string** | The description of the transition. | 
**From** | **List&lt;string&gt;** | The statuses the transition can start from. | 
**Id** | **string** | The ID of the transition. | 
**Name** | **string** | The name of the transition. | 
**To** | **string** | The status the transition goes to. | 
**Type** | **string** | The type of the transition. | 
**Properties** | **Dictionary&lt;string, Object&gt;** | The properties of the transition. | [optional] 
**Rules** | [**WorkflowRules**](WorkflowRules.md) |  | [optional] 
**Screen** | [**TransitionScreenDetails**](TransitionScreenDetails.md) |  | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

