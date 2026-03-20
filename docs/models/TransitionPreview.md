# Atlassian.Model.TransitionPreview
Details about a workflow transition in preview context.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Actions** | [**List&lt;PreviewRuleConfiguration&gt;**](PreviewRuleConfiguration.md) | The post-functions of the transition. | [optional] 
**Conditions** | [**PreviewConditionGroupConfiguration**](PreviewConditionGroupConfiguration.md) |  | [optional] 
**CustomIssueEventId** | **string** | The custom issue event ID for the transition. | [optional] 
**Description** | **string** | The description of the transition. | [optional] 
**Id** | **string** | The ID of the transition. | [optional] 
**Links** | [**List&lt;TransitionLink&gt;**](TransitionLink.md) | The statuses the transition can start from, and the mapping of ports between the statuses. | [optional] 
**Name** | **string** | The name of the transition. | [optional] 
**ToStatusReference** | **string** | The status the transition goes to. | [optional] 
**TransitionScreen** | [**PreviewRuleConfiguration**](PreviewRuleConfiguration.md) |  | [optional] 
**Triggers** | [**List&lt;PreviewTrigger&gt;**](PreviewTrigger.md) | The triggers of the transition. | [optional] 
**Type** | **string** | The transition type. | [optional] 
**Validators** | [**List&lt;PreviewRuleConfiguration&gt;**](PreviewRuleConfiguration.md) | The validators of the transition. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

