# Atlassian.Model.BulkEditShareableEntityRequest
Details of a request to bulk edit shareable entity.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Action** | **string** | Allowed action for bulk edit shareable entity | 
**EntityIds** | **List&lt;long&gt;** | The id list of shareable entities to be changed. | 
**ChangeOwnerDetails** | [**BulkChangeOwnerDetails**](BulkChangeOwnerDetails.md) | The details of change owner action. | [optional] 
**ExtendAdminPermissions** | **bool** | Whether the actions are executed by users with Administer Jira global permission. | [optional] 
**PermissionDetails** | [**PermissionDetails**](PermissionDetails.md) | The permission details to be changed. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

