# Atlassian.Model.NotificationSchemePayload
The payload for creating a notification scheme. The user has to supply the ID for the default notification scheme. For CMP this is provided in the project payload and should be left empty, for TMP it's provided using this payload

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | **string** | The description of the notification scheme | [optional] 
**Name** | **string** | The name of the notification scheme | [optional] 
**NotificationSchemeEvents** | [**List&lt;NotificationSchemeEventPayload&gt;**](NotificationSchemeEventPayload.md) | The events and notifications for the notification scheme | [optional] 
**OnConflict** | **string** | The strategy to use when there is a conflict with an existing entity | [optional] 
**Pcri** | [**ProjectCreateResourceIdentifier**](ProjectCreateResourceIdentifier.md) |  | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

