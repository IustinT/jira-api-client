# Atlassian.Model.JsonTypeBean
The schema of a field.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | The data type of the field. | [readonly] 
**VarConfiguration** | **Dictionary&lt;string, Object&gt;** | If the field is a custom field, the configuration of the field. | [optional] [readonly] 
**Custom** | **string** | If the field is a custom field, the URI of the field. | [optional] [readonly] 
**CustomId** | **long** | If the field is a custom field, the custom ID of the field. | [optional] [readonly] 
**Items** | **string** | When the data type is an array, the name of the field items within the array. | [optional] [readonly] 
**System** | **string** | If the field is a system field, the name of the field. | [optional] [readonly] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

