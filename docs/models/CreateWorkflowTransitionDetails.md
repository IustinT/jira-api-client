# Atlassian.Model.CreateWorkflowTransitionDetails
The details of a workflow transition.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | The name of the transition. The maximum length is 60 characters. | 
**To** | **string** | The status the transition goes to. | 
**Type** | **string** | The type of the transition. | 
**Description** | **string** | The description of the transition. The maximum length is 1000 characters. | [optional] 
**From** | **List&lt;string&gt;** | The statuses the transition can start from. | [optional] 
**Properties** | **Dictionary&lt;string, string&gt;** | The properties of the transition. | [optional] 
**Rules** | [**CreateWorkflowTransitionRulesDetails**](CreateWorkflowTransitionRulesDetails.md) | The rules of the transition. | [optional] 
**Screen** | [**CreateWorkflowTransitionScreenDetails**](CreateWorkflowTransitionScreenDetails.md) | The screen of the transition. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

