# Atlassian.Model.Changelog
A log of changes made to issue fields. Changelogs related to workflow associations are currently being deprecated.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Author** | [**UserDetails**](UserDetails.md) | The user who made the change. | [optional] [readonly] 
**Created** | **DateTime** | The date on which the change took place. | [optional] [readonly] 
**HistoryMetadata** | [**HistoryMetadata**](HistoryMetadata.md) | The history metadata associated with the changed. | [optional] [readonly] 
**Id** | **string** | The ID of the changelog. | [optional] [readonly] 
**Items** | [**List&lt;ChangeDetails&gt;**](ChangeDetails.md) | The list of items changed. | [optional] [readonly] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

