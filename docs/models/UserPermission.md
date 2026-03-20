# Atlassian.Model.UserPermission
Details of a permission and its availability to a user.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DeprecatedKey** | **bool** | Indicate whether the permission key is deprecated. Note that deprecated keys cannot be used in the &#x60;permissions parameter of Get my permissions. Deprecated keys are not returned by Get all permissions.&#x60; | [optional] 
**Description** | **string** | The description of the permission. | [optional] 
**HavePermission** | **bool** | Whether the permission is available to the user in the queried context. | [optional] 
**Id** | **string** | The ID of the permission. Either &#x60;id&#x60; or &#x60;key&#x60; must be specified. Use [Get all permissions](#api-rest-api-3-permissions-get) to get the list of permissions. | [optional] 
**Key** | **string** | The key of the permission. Either &#x60;id&#x60; or &#x60;key&#x60; must be specified. Use [Get all permissions](#api-rest-api-3-permissions-get) to get the list of permissions. | [optional] 
**Name** | **string** | The name of the permission. | [optional] 
**Type** | **string** | The type of the permission. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

