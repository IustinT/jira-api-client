# Atlassian.Model.Avatar
Details of an avatar.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The ID of the avatar. | 
**FileName** | **string** | The file name of the avatar icon. Returned for system avatars. | [optional] [readonly] 
**IsDeletable** | **bool** | Whether the avatar can be deleted. | [optional] [readonly] 
**IsSelected** | **bool** | Whether the avatar is used in Jira. For example, shown as a project&#39;s avatar. | [optional] [readonly] 
**IsSystemAvatar** | **bool** | Whether the avatar is a system avatar. | [optional] [readonly] 
**Owner** | **string** | The owner of the avatar. For a system avatar the owner is null (and nothing is returned). For non-system avatars this is the appropriate identifier, such as the ID for a project or the account ID for a user. | [optional] [readonly] 
**Urls** | **Dictionary&lt;string, string&gt;** | The list of avatar icon URLs. | [optional] [readonly] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

