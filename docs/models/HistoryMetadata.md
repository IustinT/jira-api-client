# Atlassian.Model.HistoryMetadata
Details of issue history metadata.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ActivityDescription** | **string** | The activity described in the history record. | [optional] 
**ActivityDescriptionKey** | **string** | The key of the activity described in the history record. | [optional] 
**Actor** | [**HistoryMetadataParticipant**](HistoryMetadataParticipant.md) | Details of the user whose action created the history record. | [optional] 
**Cause** | [**HistoryMetadataParticipant**](HistoryMetadataParticipant.md) | Details of the cause that triggered the creation the history record. | [optional] 
**Description** | **string** | The description of the history record. | [optional] 
**DescriptionKey** | **string** | The description key of the history record. | [optional] 
**EmailDescription** | **string** | The description of the email address associated the history record. | [optional] 
**EmailDescriptionKey** | **string** | The description key of the email address associated the history record. | [optional] 
**ExtraData** | **Dictionary&lt;string, string&gt;** | Additional arbitrary information about the history record. | [optional] 
**Generator** | [**HistoryMetadataParticipant**](HistoryMetadataParticipant.md) | Details of the system that generated the history record. | [optional] 
**Type** | **string** | The type of the history record. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

