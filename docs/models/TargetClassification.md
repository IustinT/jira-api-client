# Atlassian.Model.TargetClassification
Classification mapping for classifications in source issues to respective target classification.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Classifications** | **Dictionary&lt;string, List&lt;string&gt;&gt;** | An object with the key as the ID of the target classification and value with the list of the IDs of the current source classifications. | 
**IssueType** | **string** | ID of the source issueType to which issues present in &#x60;issueIdOrKeys&#x60; belongs. | [optional] 
**ProjectKeyOrId** | **string** | ID or key of the source project to which issues present in &#x60;issueIdOrKeys&#x60; belongs. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

