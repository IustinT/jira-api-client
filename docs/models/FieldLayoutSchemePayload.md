# Atlassian.Model.FieldLayoutSchemePayload
Deprecated use [fieldAssociationScheme](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-field-schemes/#api-group-field-schemes) instead Defines the payload for the field layout schemes. See [ Field configuration scheme](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issue-field-configurations/#api-rest-api-3-fieldconfigurationscheme-post).  [ How to configure a field configuration scheme](https://support.atlassian.com/jira-cloud-administration/docs/configure-a-field-configuration-scheme/).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DefaultFieldLayout** | [**ProjectCreateResourceIdentifier**](ProjectCreateResourceIdentifier.md) |  | [optional] 
**Description** | **string** | The description of the field layout scheme | [optional] 
**ExplicitMappings** | [**Dictionary&lt;string, ProjectCreateResourceIdentifier&gt;**](ProjectCreateResourceIdentifier.md) | There is a default configuration \&quot;fieldlayout\&quot; that is applied to all issue types using this scheme that don&#39;t have an explicit mapping users can create (or re-use existing) configurations for other issue types and map them to this scheme | [optional] 
**Name** | **string** | The name of the field layout scheme | [optional] 
**Pcri** | [**ProjectCreateResourceIdentifier**](ProjectCreateResourceIdentifier.md) |  | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

