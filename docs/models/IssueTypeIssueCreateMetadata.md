# Atlassian.Model.IssueTypeIssueCreateMetadata
Details of the issue creation metadata for an issue type.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AvatarId** | **long** | The ID of the issue type&#39;s avatar. | [optional] [readonly] 
**Description** | **string** | The description of the issue type. | [optional] [readonly] 
**EntityId** | **Guid** | Unique ID for next-gen projects. | [optional] [readonly] 
**Expand** | **string** | Expand options that include additional issue type metadata details in the response. | [optional] [readonly] 
**Fields** | [**Dictionary&lt;string, FieldMetadata&gt;**](FieldMetadata.md) | List of the fields available when creating an issue for the issue type. | [optional] [readonly] 
**HierarchyLevel** | **int** | Hierarchy level of the issue type. | [optional] [readonly] 
**IconUrl** | **string** | The URL of the issue type&#39;s avatar. | [optional] [readonly] 
**Id** | **string** | The ID of the issue type. | [optional] [readonly] 
**Name** | **string** | The name of the issue type. | [optional] [readonly] 
**Scope** | [**Scope**](Scope.md) | Details of the next-gen projects the issue type is available in. | [optional] [readonly] 
**Self** | **string** | The URL of these issue type details. | [optional] [readonly] 
**Subtask** | **bool** | Whether this issue type is used to create subtasks. | [optional] [readonly] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

