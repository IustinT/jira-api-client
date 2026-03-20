# Atlassian.Model.BulkOperationProgress

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Created** | **DateTime** | A timestamp of when the task was submitted. | [optional] 
**FailedAccessibleIssues** | **Dictionary&lt;string, List&lt;string&gt;&gt;** | Map of issue IDs for which the operation failed and that the user has permission to view, to their one or more reasons for failure. These reasons are open-ended text descriptions of the error and are not selected from a predefined list of standard reasons. | [optional] 
**InvalidOrInaccessibleIssueCount** | **int** | The number of issues that are either invalid or issues that the user doesn&#39;t have permission to view, regardless of the success or failure of the operation. | [optional] 
**ProcessedAccessibleIssues** | **List&lt;long&gt;** | List of issue IDs for which the operation was successful and that the user has permission to view. | [optional] 
**ProgressPercent** | **long** | Progress of the task as a percentage. | [optional] 
**Started** | **DateTime** | A timestamp of when the task was started. | [optional] 
**Status** | **string** | The status of the task. | [optional] 
**SubmittedBy** | [**User**](User.md) |  | [optional] 
**TaskId** | **string** | The ID of the task. | [optional] [readonly] 
**TotalIssueCount** | **int** | The number of issues that the bulk operation was attempted on. | [optional] 
**Updated** | **DateTime** | A timestamp of when the task progress was last updated. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

