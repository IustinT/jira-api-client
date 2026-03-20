# Atlassian.Model.CustomFieldPayload
Defines the payload for the custom field definitions. See https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issue-fields/\\#api-rest-api-3-field-post

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CfType** | **string** | The type of the custom field | [optional] 
**Description** | **string** | The description of the custom field | [optional] 
**Name** | **string** | The name of the custom field | [optional] 
**OnConflict** | **string** | The strategy to use when there is a conflict with an existing custom field. FAIL - Fail execution, this always needs to be unique; USE - Use the existing entity and ignore new entity parameters | [optional] 
**Pcri** | [**ProjectCreateResourceIdentifier**](ProjectCreateResourceIdentifier.md) |  | [optional] 
**Scope** | **string** | Allows an overwrite to declare the new Custom Field to be created as a GLOBAL-scoped field. Leave this as empty or null to use the project&#39;s default scope. | [optional] 
**SearcherKey** | **string** | The searcher key of the custom field | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

