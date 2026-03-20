# Atlassian.Model.ProjectRoleDetails
Details about a project role.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Admin** | **bool** | Whether this role is the admin role for the project. | [optional] [readonly] 
**Default** | **bool** | Whether this role is the default role for the project. | [optional] [readonly] 
**Description** | **string** | The description of the project role. | [optional] [readonly] 
**Id** | **long** | The ID of the project role. | [optional] [readonly] 
**Name** | **string** | The name of the project role. | [optional] 
**RoleConfigurable** | **bool** | Whether the roles are configurable for this project. | [optional] [readonly] 
**Scope** | [**Scope**](Scope.md) | The scope of the role. Indicated for roles associated with [next-gen projects](https://confluence.atlassian.com/x/loMyO). | [optional] [readonly] 
**Self** | **string** | The URL the project role details. | [optional] [readonly] 
**TranslatedName** | **string** | The translated name of the project role. | [optional] 
**Type** | **string** | The type of the project role. This is \&quot;DEFAULT\&quot; or \&quot;GUEST\\_ROLE\&quot;. | [optional] [readonly] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

