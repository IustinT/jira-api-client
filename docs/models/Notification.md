# Atlassian.Model.Notification
Details about a notification.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**HtmlBody** | **string** | The HTML body of the email notification for the issue. | [optional] 
**Restrict** | [**NotificationRecipientsRestrictions**](NotificationRecipientsRestrictions.md) | Restricts the notifications to users with the specified permissions. | [optional] 
**Subject** | **string** | The subject of the email notification for the issue. If this is not specified, then the subject is set to the issue key and summary. | [optional] 
**TextBody** | **string** | The plain text body of the email notification for the issue. | [optional] 
**To** | [**NotificationRecipients**](NotificationRecipients.md) | The recipients of the email notification for the issue. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

