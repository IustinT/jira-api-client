# Atlassian.Model.ApplicationRole
Details of an application role.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DefaultGroups** | **List&lt;string&gt;** | The groups that are granted default access for this application role. As a group&#39;s name can change, use of &#x60;defaultGroupsDetails&#x60; is recommended to identify a groups. | [optional] 
**DefaultGroupsDetails** | [**List&lt;GroupName&gt;**](GroupName.md) | The groups that are granted default access for this application role. | [optional] 
**Defined** | **bool** | Deprecated. | [optional] 
**GroupDetails** | [**List&lt;GroupName&gt;**](GroupName.md) | The groups associated with the application role. | [optional] 
**Groups** | **List&lt;string&gt;** | The groups associated with the application role. As a group&#39;s name can change, use of &#x60;groupDetails&#x60; is recommended to identify a groups. | [optional] 
**HasUnlimitedSeats** | **bool** |  | [optional] 
**Key** | **string** | The key of the application role. | [optional] 
**Name** | **string** | The display name of the application role. | [optional] 
**NumberOfSeats** | **int** | The maximum count of users on your license. | [optional] 
**Platform** | **bool** | Indicates if the application role belongs to Jira platform (&#x60;jira-core&#x60;). | [optional] 
**RemainingSeats** | **int** | The count of users remaining on your license. | [optional] 
**SelectedByDefault** | **bool** | Determines whether this application role should be selected by default on user creation. | [optional] 
**UserCount** | **int** | The number of users counting against your license. | [optional] 
**UserCountDescription** | **string** | The [type of users](https://confluence.atlassian.com/x/lRW3Ng) being counted against your license. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

