# Atlassian.Model.PermissionScheme
Details of a permission scheme.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | The name of the permission scheme. Must be unique. | 
**Description** | **string** | A description for the permission scheme. | [optional] 
**Expand** | **string** | The expand options available for the permission scheme. | [optional] [readonly] 
**Id** | **long** | The ID of the permission scheme. | [optional] [readonly] 
**Permissions** | [**List&lt;PermissionGrant&gt;**](PermissionGrant.md) | The permission scheme to create or update. See [About permission schemes and grants](../api-group-permission-schemes/#about-permission-schemes-and-grants) for more information. | [optional] 
**Scope** | [**Scope**](Scope.md) | The scope of the permission scheme. | [optional] 
**Self** | **string** | The URL of the permission scheme. | [optional] [readonly] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

