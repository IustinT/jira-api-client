# Atlassian.Model.FieldLayoutPayload
Defines the payload for the field layouts. See https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issue-field-configurations/\\#api-group-issue-field-configurations\" + fieldlayout is what users would see as \"Field Configuration\" in Jira's UI - https://support.atlassian.com/jira-cloud-administration/docs/manage-issue-field-configurations/

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VarConfiguration** | [**List&lt;FieldLayoutConfiguration&gt;**](FieldLayoutConfiguration.md) | The field layout configuration. See https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issue-field-configurations/\\#api-rest-api-3-fieldconfiguration-post | [optional] 
**Description** | **string** | The description of the field layout | [optional] 
**Name** | **string** | The name of the field layout | [optional] 
**Pcri** | [**ProjectCreateResourceIdentifier**](ProjectCreateResourceIdentifier.md) |  | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

