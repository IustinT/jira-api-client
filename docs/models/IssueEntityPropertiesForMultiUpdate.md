# Atlassian.Model.IssueEntityPropertiesForMultiUpdate
An issue ID with entity property values. See [Entity properties](https://developer.atlassian.com/cloud/jira/platform/jira-entity-properties/) for more information.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IssueID** | **long** | The ID of the issue. | [optional] 
**Properties** | [**Dictionary&lt;string, JsonNode&gt;**](JsonNode.md) | Entity properties to set on the issue. The maximum length of an issue property value is 32768 characters. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

