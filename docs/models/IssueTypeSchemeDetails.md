# Atlassian.Model.IssueTypeSchemeDetails
Details of an issue type scheme and its associated issue types.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IssueTypeIds** | **List&lt;string&gt;** | The list of issue types IDs of the issue type scheme. At least one standard issue type ID is required. | 
**Name** | **string** | The name of the issue type scheme. The name must be unique. The maximum length is 255 characters. | 
**DefaultIssueTypeId** | **string** | The ID of the default issue type of the issue type scheme. This ID must be included in &#x60;issueTypeIds&#x60;. | [optional] 
**Description** | **string** | The description of the issue type scheme. The maximum length is 4000 characters. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

