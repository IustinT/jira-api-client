# Atlassian.Model.Worklog
Details of a worklog.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Author** | [**UserDetails**](UserDetails.md) | Details of the user who created the worklog. | [optional] [readonly] 
**Comment** | **Object** | A comment about the worklog in [Atlassian Document Format](https://developer.atlassian.com/cloud/jira/platform/apis/document/structure/). Optional when creating or updating a worklog. | [optional] 
**Created** | **DateTime** | The datetime on which the worklog was created. | [optional] [readonly] 
**Id** | **string** | The ID of the worklog record. | [optional] [readonly] 
**IssueId** | **string** | The ID of the issue this worklog is for. | [optional] [readonly] 
**Properties** | [**List&lt;EntityProperty&gt;**](EntityProperty.md) | Details of properties for the worklog. Optional when creating or updating a worklog. | [optional] 
**Self** | **string** | The URL of the worklog item. | [optional] [readonly] 
**Started** | **DateTime** | The datetime on which the worklog effort was started. Required when creating a worklog. Optional when updating a worklog. | [optional] 
**TimeSpent** | **string** | The time spent working on the issue as days (\\#d), hours (\\#h), or minutes (\\#m or \\#). Required when creating a worklog if &#x60;timeSpentSeconds&#x60; isn&#39;t provided. Optional when updating a worklog. Cannot be provided if &#x60;timeSpentSecond&#x60; is provided. | [optional] 
**TimeSpentSeconds** | **long** | The time in seconds spent working on the issue. Required when creating a worklog if &#x60;timeSpent&#x60; isn&#39;t provided. Optional when updating a worklog. Cannot be provided if &#x60;timeSpent&#x60; is provided. | [optional] 
**UpdateAuthor** | [**UserDetails**](UserDetails.md) | Details of the user who last updated the worklog. | [optional] [readonly] 
**Updated** | **DateTime** | The datetime on which the worklog was last updated. | [optional] [readonly] 
**Visibility** | [**Visibility**](Visibility.md) | Details about any restrictions in the visibility of the worklog. Optional when creating or updating a worklog. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

