# Atlassian.Model.BulkChangelogRequestBean
Request bean for bulk changelog retrieval

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IssueIdsOrKeys** | **List&lt;string&gt;** | List of issue IDs/keys to fetch changelogs for | 
**FieldIds** | **List&lt;string&gt;** | List of field IDs to filter changelogs | [optional] 
**MaxResults** | **int** | The maximum number of items to return per page | [optional] [default to 1000]
**NextPageToken** | **string** | The cursor for pagination | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

