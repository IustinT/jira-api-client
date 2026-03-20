# Atlassian.Model.VersionIssueCounts
Various counts of issues within a version.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CustomFieldUsage** | [**List&lt;VersionUsageInCustomField&gt;**](VersionUsageInCustomField.md) | List of custom fields using the version. | [optional] [readonly] 
**IssueCountWithCustomFieldsShowingVersion** | **long** | Count of issues where a version custom field is set to the version. | [optional] [readonly] 
**IssuesAffectedCount** | **long** | Count of issues where the &#x60;affectedVersion&#x60; is set to the version. | [optional] [readonly] 
**IssuesFixedCount** | **long** | Count of issues where the &#x60;fixVersion&#x60; is set to the version. | [optional] [readonly] 
**Self** | **string** | The URL of these count details. | [optional] [readonly] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

