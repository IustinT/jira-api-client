# Atlassian.Model.DeleteAndReplaceVersionBean

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CustomFieldReplacementList** | [**List&lt;CustomFieldReplacement&gt;**](CustomFieldReplacement.md) | An array of custom field IDs (&#x60;customFieldId&#x60;) and version IDs (&#x60;moveTo&#x60;) to update when the fields contain the deleted version. | [optional] 
**MoveAffectedIssuesTo** | **long** | The ID of the version to update &#x60;affectedVersion&#x60; to when the field contains the deleted version. | [optional] 
**MoveFixIssuesTo** | **long** | The ID of the version to update &#x60;fixVersion&#x60; to when the field contains the deleted version. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

