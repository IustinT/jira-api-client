# Atlassian.Model.WorkflowPayload
The payload for creating workflow, see https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-workflows/\\#api-rest-api-3-workflows-create-post

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | **string** | The description of the workflow | [optional] 
**LoopedTransitionContainerLayout** | [**WorkflowStatusLayoutPayload**](WorkflowStatusLayoutPayload.md) |  | [optional] 
**Name** | **string** | The name of the workflow | [optional] 
**OnConflict** | **string** | The strategy to use if there is a conflict with another workflow | [optional] [default to OnConflictEnum.NEW]
**Pcri** | [**ProjectCreateResourceIdentifier**](ProjectCreateResourceIdentifier.md) |  | [optional] 
**StartPointLayout** | [**WorkflowStatusLayoutPayload**](WorkflowStatusLayoutPayload.md) |  | [optional] 
**Statuses** | [**List&lt;WorkflowStatusPayload&gt;**](WorkflowStatusPayload.md) | The statuses to be used in the workflow | [optional] 
**Transitions** | [**List&lt;TransitionPayload&gt;**](TransitionPayload.md) | The transitions for the workflow | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

