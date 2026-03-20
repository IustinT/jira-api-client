# Atlassian.Model.FieldReferenceData
Details of a field that can be used in advanced searches.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Auto** | **string** | Whether the field provide auto-complete suggestions. | [optional] 
**Cfid** | **string** | If the item is a custom field, the ID of the custom field. | [optional] 
**Deprecated** | **string** | Whether this field has been deprecated. | [optional] 
**DeprecatedSearcherKey** | **string** | The searcher key of the field, only passed when the field is deprecated. | [optional] 
**DisplayName** | **string** | The display name contains the following:   *  for system fields, the field name. For example, &#x60;Summary&#x60;.  *  for collapsed custom fields, the field name followed by a hyphen and then the field name and field type. For example, &#x60;Component - Component[Dropdown]&#x60;.  *  for other custom fields, the field name followed by a hyphen and then the custom field ID. For example, &#x60;Component - cf[10061]&#x60;. | [optional] 
**Operators** | **List&lt;string&gt;** | The valid search operators for the field. | [optional] 
**Orderable** | **string** | Whether the field can be used in a query&#39;s &#x60;ORDER BY&#x60; clause. | [optional] 
**Searchable** | **string** | Whether the content of this field can be searched. | [optional] 
**Types** | **List&lt;string&gt;** | The data types of items in the field. | [optional] 
**Value** | **string** | The field identifier. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

