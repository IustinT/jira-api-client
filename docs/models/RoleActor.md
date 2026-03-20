# Atlassian.Model.RoleActor
Details about a user assigned to a project role.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ActorGroup** | [**ProjectRoleGroup**](ProjectRoleGroup.md) |  | [optional] [readonly] 
**ActorUser** | [**ProjectRoleUser**](ProjectRoleUser.md) |  | [optional] [readonly] 
**AvatarUrl** | **string** | The avatar of the role actor. | [optional] [readonly] 
**DisplayName** | **string** | The display name of the role actor. For users, depending on the user’s privacy setting, this may return an alternative value for the user&#39;s name. | [optional] [readonly] 
**Id** | **long** | The ID of the role actor. | [optional] [readonly] 
**Name** | **string** | This property is no longer available and will be removed from the documentation soon. See the [deprecation notice](https://developer.atlassian.com/cloud/jira/platform/deprecation-notice-user-privacy-api-migration-guide/) for details. | [optional] [readonly] 
**Type** | **string** | The type of role actor. | [optional] [readonly] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

