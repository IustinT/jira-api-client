# Atlassian.Model.CreatePriorityDetails
Details of an issue priority.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | The name of the priority. Must be unique. | 
**StatusColor** | **string** | The status color of the priority in 3-digit or 6-digit hexadecimal format. | 
**AvatarId** | **long** | The ID for the avatar for the priority. Either the iconUrl or avatarId must be defined, but not both. This parameter is nullable and will become mandatory once the iconUrl parameter is deprecated. | [optional] 
**Description** | **string** | The description of the priority. | [optional] 
**IconUrl** | **string** | The URL of an icon for the priority. Accepted protocols are HTTP and HTTPS. Built in icons can also be used. Either the iconUrl or avatarId must be defined, but not both. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

