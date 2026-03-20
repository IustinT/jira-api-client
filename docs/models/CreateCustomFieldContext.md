# Atlassian.Model.CreateCustomFieldContext
The details of a created custom field context.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | The name of the context. | 
**Description** | **string** | The description of the context. | [optional] 
**Id** | **string** | The ID of the context. | [optional] [readonly] 
**IssueTypeIds** | **List&lt;string&gt;** | The list of issue types IDs for the context. If the list is empty, the context refers to all issue types. | [optional] 
**ProjectIds** | **List&lt;string&gt;** | The list of project IDs associated with the context. If the list is empty, the context is global. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

