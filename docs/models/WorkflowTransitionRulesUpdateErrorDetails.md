# Atlassian.Model.WorkflowTransitionRulesUpdateErrorDetails
Details of any errors encountered while updating workflow transition rules for a workflow.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RuleUpdateErrors** | [**Dictionary&lt;string, List&lt;string&gt;&gt;**](Set.md) | A list of transition rule update errors, indexed by the transition rule ID. Any transition rule that appears here wasn&#39;t updated. | 
**UpdateErrors** | **List&lt;string&gt;** | The list of errors that specify why the workflow update failed. The workflow was not updated if the list contains any entries. | 
**WorkflowId** | [**WorkflowId**](WorkflowId.md) |  | 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

