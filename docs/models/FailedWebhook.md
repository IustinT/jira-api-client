# Atlassian.Model.FailedWebhook
Details about a failed webhook.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FailureTime** | **long** | The time the webhook was added to the list of failed webhooks (that is, the time of the last failed retry). | 
**Id** | **string** | The webhook ID, as sent in the &#x60;X-Atlassian-Webhook-Identifier&#x60; header with the webhook. | 
**Url** | **string** | The original webhook destination. | 
**Body** | **string** | The webhook body. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

