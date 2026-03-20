# Atlassian.Model.IssueTransition
Details of an issue transition.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Expand** | **string** | Expand options that include additional transition details in the response. | [optional] [readonly] 
**Fields** | [**Dictionary&lt;string, FieldMetadata&gt;**](FieldMetadata.md) | Details of the fields associated with the issue transition screen. Use this information to populate &#x60;fields&#x60; and &#x60;update&#x60; in a transition request. | [optional] [readonly] 
**HasScreen** | **bool** | Whether there is a screen associated with the issue transition. | [optional] [readonly] 
**Id** | **string** | The ID of the issue transition. Required when specifying a transition to undertake. | [optional] 
**IsAvailable** | **bool** | Whether the transition is available to be performed. | [optional] [readonly] 
**IsConditional** | **bool** | Whether the issue has to meet criteria before the issue transition is applied. | [optional] [readonly] 
**IsGlobal** | **bool** | Whether the issue transition is global, that is, the transition is applied to issues regardless of their status. | [optional] [readonly] 
**IsInitial** | **bool** | Whether this is the initial issue transition for the workflow. | [optional] [readonly] 
**Looped** | **bool** |  | [optional] 
**Name** | **string** | The name of the issue transition. | [optional] [readonly] 
**To** | [**StatusDetails**](StatusDetails.md) | Details of the issue status after the transition. | [optional] [readonly] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

