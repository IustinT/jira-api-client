# Atlassian.Model.AuditRecordBean
An audit record.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AssociatedItems** | [**List&lt;AssociatedItemBean&gt;**](AssociatedItemBean.md) | The list of items associated with the changed record. | [optional] [readonly] 
**AuthorKey** | **string** | Deprecated, use &#x60;authorAccountId&#x60; instead. The key of the user who created the audit record. | [optional] [readonly] 
**Category** | **string** | The category of the audit record. For a list of these categories, see the help article [Auditing in Jira applications](https://confluence.atlassian.com/x/noXKM). | [optional] [readonly] 
**ChangedValues** | [**List&lt;ChangedValueBean&gt;**](ChangedValueBean.md) | The list of values changed in the record event. | [optional] [readonly] 
**Created** | **DateTime** | The date and time on which the audit record was created. | [optional] [readonly] 
**Description** | **string** | The description of the audit record. | [optional] [readonly] 
**EventSource** | **string** | The event the audit record originated from. | [optional] [readonly] 
**Id** | **long** | The ID of the audit record. | [optional] [readonly] 
**ObjectItem** | [**AssociatedItemBean**](AssociatedItemBean.md) |  | [optional] 
**RemoteAddress** | **string** | The URL of the computer where the creation of the audit record was initiated. | [optional] [readonly] 
**Summary** | **string** | The summary of the audit record. | [optional] [readonly] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

