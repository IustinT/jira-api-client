# Atlassian.Model.IssueTypeScreenSchemePayload
Defines the payload for the issue type screen schemes. See https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issue-type-screen-schemes/\\#api-rest-api-3-issuetypescreenscheme-post

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DefaultScreenScheme** | [**ProjectCreateResourceIdentifier**](ProjectCreateResourceIdentifier.md) |  | [optional] 
**Description** | **string** | The description of the issue type screen scheme | [optional] 
**ExplicitMappings** | [**Dictionary&lt;string, ProjectCreateResourceIdentifier&gt;**](ProjectCreateResourceIdentifier.md) | The IDs of the screen schemes for the issue type IDs and default. A default entry is required to create an issue type screen scheme, it defines the mapping for all issue types without a screen scheme. | [optional] 
**Name** | **string** | The name of the issue type screen scheme | [optional] 
**Pcri** | [**ProjectCreateResourceIdentifier**](ProjectCreateResourceIdentifier.md) |  | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

