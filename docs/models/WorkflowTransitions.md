# Atlassian.Model.WorkflowTransitions
The transitions of the workflow.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Actions** | [**List&lt;WorkflowRuleConfiguration&gt;**](WorkflowRuleConfiguration.md) | The post-functions of the transition. | [optional] 
**Conditions** | [**ConditionGroupConfiguration**](ConditionGroupConfiguration.md) |  | [optional] 
**CustomIssueEventId** | **string** | The custom event ID of the transition. | [optional] 
**Description** | **string** | The description of the transition. | [optional] 
**Id** | **string** | The ID of the transition. | [optional] 
**Links** | [**List&lt;WorkflowTransitionLinks&gt;**](WorkflowTransitionLinks.md) | The statuses the transition can start from, and the mapping of ports between the statuses. | [optional] 
**Name** | **string** | The name of the transition. | [optional] 
**Properties** | **Dictionary&lt;string, string&gt;** | The properties of the transition. | [optional] 
**ToStatusReference** | **string** | The status the transition goes to. | [optional] 
**TransitionScreen** | [**WorkflowRuleConfiguration**](WorkflowRuleConfiguration.md) |  | [optional] 
**Triggers** | [**List&lt;WorkflowTrigger&gt;**](WorkflowTrigger.md) | The triggers of the transition. | [optional] 
**Type** | **string** | The transition type. | [optional] 
**Validators** | [**List&lt;WorkflowRuleConfiguration&gt;**](WorkflowRuleConfiguration.md) | The validators of the transition. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

