# Atlassian.Model.PermissionPayloadDTO
The payload to create a permission scheme

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AddAddonRole** | **bool** | Configuration to generate addon role. Default is false if null. Only applies to GLOBAL-scoped permission scheme | [optional] 
**Description** | **string** | The description of the permission scheme | [optional] 
**Grants** | [**List&lt;PermissionGrantDTO&gt;**](PermissionGrantDTO.md) | List of permission grants | [optional] 
**Name** | **string** | The name of the permission scheme | [optional] 
**OnConflict** | **string** | The strategy to use when there is a conflict with an existing permission scheme. FAIL - Fail execution, this always needs to be unique; USE - Use the existing entity and ignore new entity parameters; NEW - If the entity exist, try and create a new one with a different name | [optional] [default to OnConflictEnum.FAIL]
**Pcri** | [**ProjectCreateResourceIdentifier**](ProjectCreateResourceIdentifier.md) |  | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

