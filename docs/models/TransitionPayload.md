# Atlassian.Model.TransitionPayload
The payload for creating a transition in a workflow. Can be DIRECTED, GLOBAL, SELF-LOOPED, GLOBAL LOOPED

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Actions** | [**List&lt;RulePayload&gt;**](RulePayload.md) | The actions that are performed when the transition is made | [optional] 
**Conditions** | [**ConditionGroupPayload**](ConditionGroupPayload.md) |  | [optional] 
**CustomIssueEventId** | **string** | Mechanism in Jira for triggering certain actions, like notifications, automations, etc. Unless a custom notification scheme is configure, it&#39;s better not to provide any value here | [optional] 
**Description** | **string** | The description of the transition | [optional] 
**From** | [**List&lt;FromLayoutPayload&gt;**](FromLayoutPayload.md) | The statuses that the transition can be made from | [optional] 
**Id** | **int** | The id of the transition | [optional] 
**Name** | **string** | The name of the transition | [optional] 
**Properties** | **Dictionary&lt;string, string&gt;** | The properties of the transition | [optional] 
**To** | [**ToLayoutPayload**](ToLayoutPayload.md) |  | [optional] 
**TransitionScreen** | [**RulePayload**](RulePayload.md) |  | [optional] 
**Triggers** | [**List&lt;RulePayload&gt;**](RulePayload.md) | The triggers that are performed when the transition is made | [optional] 
**Type** | **string** | The type of the transition | [optional] 
**Validators** | [**List&lt;RulePayload&gt;**](RulePayload.md) | The validators that are performed when the transition is made | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

