# Atlassian.Model.JiraExpressionAnalysis
Details about the analysed Jira expression.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Expression** | **string** | The analysed expression. | 
**Valid** | **bool** | Whether the expression is valid and the interpreter will evaluate it. Note that the expression may fail at runtime (for example, if it executes too many expensive operations). | 
**Complexity** | [**JiraExpressionComplexity**](JiraExpressionComplexity.md) |  | [optional] 
**Errors** | [**List&lt;JiraExpressionValidationError&gt;**](JiraExpressionValidationError.md) | A list of validation errors. Not included if the expression is valid. | [optional] 
**Type** | **string** | EXPERIMENTAL. The inferred type of the expression. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

