# Atlassian.Model.UpdateFieldSchemeParametersRequest
Request bean for updating field scheme parameters across multiple schemes and work types.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Parameters** | [**FieldsSchemeItemParameter**](FieldsSchemeItemParameter.md) |  | [optional] 
**SchemeIds** | **List&lt;long&gt;** | The list of field scheme IDs to update | [optional] 
**WorkTypeParameters** | [**List&lt;FieldsSchemeItemWorkTypeParameter&gt;**](FieldsSchemeItemWorkTypeParameter.md) | The list of work type-specific parameter overrides, may be empty if only default parameters are being updated | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

