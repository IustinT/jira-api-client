# Atlassian.Model.AssociateSecuritySchemeWithProjectDetails
Issue security scheme, project, and remapping details.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProjectId** | **string** | The ID of the project. | 
**SchemeId** | **string** | The ID of the issue security scheme. Providing null will clear the association with the issue security scheme. | 
**OldToNewSecurityLevelMappings** | [**List&lt;OldToNewSecurityLevelMappingsBean&gt;**](OldToNewSecurityLevelMappingsBean.md) | The list of scheme levels which should be remapped to new levels of the issue security scheme. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

