# Atlassian.Model.OrderOfCustomFieldOptions
An ordered list of custom field option IDs and information on where to move them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CustomFieldOptionIds** | **List&lt;string&gt;** | A list of IDs of custom field options to move. The order of the custom field option IDs in the list is the order they are given after the move. The list must contain custom field options or cascading options, but not both. | 
**After** | **string** | The ID of the custom field option or cascading option to place the moved options after. Required if &#x60;position&#x60; isn&#39;t provided. | [optional] 
**Position** | **string** | The position the custom field options should be moved to. Required if &#x60;after&#x60; isn&#39;t provided. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

