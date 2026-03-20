# Atlassian.Model.PreviewConditionGroupConfiguration
Condition group configuration for workflow transitions.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ConditionGroups** | [**List&lt;PreviewConditionGroupConfiguration&gt;**](PreviewConditionGroupConfiguration.md) | The nested conditions of the condition group. | [optional] 
**Conditions** | [**List&lt;PreviewRuleConfiguration&gt;**](PreviewRuleConfiguration.md) | The rules for this condition. | [optional] 
**Operation** | **string** | Determines how the conditions in the group are evaluated. Accepts either &#x60;ANY&#x60; or &#x60;ALL&#x60;. If &#x60;ANY&#x60; is used, at least one condition in the group must be true for the group to evaluate to true. If &#x60;ALL&#x60; is used, all conditions in the group must be true for the group to evaluate to true. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

