# Atlassian.Model.JiraExpressionValidationError
Details about syntax and type errors. The error details apply to the entire expression, unless the object includes:   *  `line` and `column`  *  `expression`

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Message** | **string** | Details about the error. | 
**Type** | **string** | The error type. | 
**Column** | **int** | The text column in which the error occurred. | [optional] 
**Expression** | **string** | The part of the expression in which the error occurred. | [optional] 
**Line** | **int** | The text line in which the error occurred. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

