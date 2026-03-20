# Atlassian.Model.ParsedJqlQuery
Details of a parsed JQL query.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Query** | **string** | The JQL query that was parsed and validated. | 
**Errors** | **List&lt;string&gt;** | The list of syntax or validation errors. | [optional] 
**Structure** | [**JqlQuery**](JqlQuery.md) | The syntax tree of the query. Empty if the query was invalid. | [optional] 
**Warnings** | **List&lt;string&gt;** | The list of warning messages | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

