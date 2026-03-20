# Atlassian.Model.FieldCreateMetadata
The metadata describing an issue field for createmeta.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FieldId** | **string** | The field id. | [readonly] 
**Key** | **string** | The key of the field. | [readonly] 
**Name** | **string** | The name of the field. | [readonly] 
**Operations** | **List&lt;string&gt;** | The list of operations that can be performed on the field. | [readonly] 
**Required** | **bool** | Whether the field is required. | [readonly] 
**Schema** | [**JsonTypeBean**](JsonTypeBean.md) | The data type of the field. | [readonly] 
**AllowedValues** | **List&lt;Object&gt;** | The list of values allowed in the field. | [optional] [readonly] 
**AutoCompleteUrl** | **string** | The URL that can be used to automatically complete the field. | [optional] [readonly] 
**VarConfiguration** | **Dictionary&lt;string, Object&gt;** | The configuration properties. | [optional] [readonly] 
**DefaultValue** | **Object** | The default value of the field. | [optional] [readonly] 
**HasDefaultValue** | **bool** | Whether the field has a default value. | [optional] [readonly] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

