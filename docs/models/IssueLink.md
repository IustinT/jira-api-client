# Atlassian.Model.IssueLink
Details of a link between issues.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**InwardIssue** | [**LinkedIssue**](LinkedIssue.md) | Provides details about the linked issue. If presenting this link in a user interface, use the &#x60;inward&#x60; field of the issue link type to label the link. | 
**OutwardIssue** | [**LinkedIssue**](LinkedIssue.md) | Provides details about the linked issue. If presenting this link in a user interface, use the &#x60;outward&#x60; field of the issue link type to label the link. | 
**Type** | [**IssueLinkType**](IssueLinkType.md) | The type of link between the issues. | 
**Id** | **string** | The ID of the issue link. | [optional] [readonly] 
**Self** | **string** | The URL of the issue link. | [optional] [readonly] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

