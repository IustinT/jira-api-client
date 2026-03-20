# Atlassian.Model.Webhook
A webhook.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Events** | **List&lt;Webhook.EventsEnum&gt;** | The Jira events that trigger the webhook. | 
**Id** | **long** | The ID of the webhook. | 
**JqlFilter** | **string** | The JQL filter that specifies which issues the webhook is sent for. | 
**Url** | **string** | The URL that specifies where the webhooks are sent. | 
**ExpirationDate** | **long** | The date after which the webhook is no longer sent. Use [Extend webhook life](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-webhooks/#api-rest-api-3-webhook-refresh-put) to extend the date. | [optional] [readonly] 
**FieldIdsFilter** | **List&lt;string&gt;** | A list of field IDs. When the issue changelog contains any of the fields, the webhook &#x60;jira:issue_updated&#x60; is sent. If this parameter is not present, the app is notified about all field updates. | [optional] 
**IssuePropertyKeysFilter** | **List&lt;string&gt;** | A list of issue property keys. A change of those issue properties triggers the &#x60;issue_property_set&#x60; or &#x60;issue_property_deleted&#x60; webhooks. If this parameter is not present, the app is notified about all issue property updates. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

