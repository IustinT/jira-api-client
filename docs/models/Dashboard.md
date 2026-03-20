# Atlassian.Model.Dashboard
Details of a dashboard.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AutomaticRefreshMs** | **int** | The automatic refresh interval for the dashboard in milliseconds. | [optional] [readonly] 
**Description** | **string** |  | [optional] 
**EditPermissions** | [**List&lt;SharePermission&gt;**](SharePermission.md) | The details of any edit share permissions for the dashboard. | [optional] [readonly] 
**Id** | **string** | The ID of the dashboard. | [optional] [readonly] 
**IsFavourite** | **bool** | Whether the dashboard is selected as a favorite by the user. | [optional] [readonly] 
**IsWritable** | **bool** | Whether the current user has permission to edit the dashboard. | [optional] [readonly] 
**Name** | **string** | The name of the dashboard. | [optional] [readonly] 
**Owner** | [**UserBean**](UserBean.md) | The owner of the dashboard. | [optional] [readonly] 
**Popularity** | **long** | The number of users who have this dashboard as a favorite. | [optional] [readonly] 
**Rank** | **int** | The rank of this dashboard. | [optional] [readonly] 
**Self** | **string** | The URL of these dashboard details. | [optional] [readonly] 
**SharePermissions** | [**List&lt;SharePermission&gt;**](SharePermission.md) | The details of any view share permissions for the dashboard. | [optional] [readonly] 
**SystemDashboard** | **bool** | Whether the current dashboard is system dashboard. | [optional] [readonly] 
**View** | **string** | The URL of the dashboard. | [optional] [readonly] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

