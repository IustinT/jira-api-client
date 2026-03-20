# Atlassian.Model.PermissionHolder
Details of a user, group, field, or project role that holds a permission. See [Holder object](../api-group-permission-schemes/#holder-object) in *Get all permission schemes* for more information.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | The type of permission holder. | 
**Expand** | **string** | Expand options that include additional permission holder details in the response. | [optional] [readonly] 
**Parameter** | **string** | As a group&#39;s name can change, use of &#x60;value&#x60; is recommended. The identifier associated withthe &#x60;type&#x60; value that defines the holder of the permission. | [optional] 
**Value** | **string** | The identifier associated with the &#x60;type&#x60; value that defines the holder of the permission. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

