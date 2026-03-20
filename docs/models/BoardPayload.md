# Atlassian.Model.BoardPayload
The payload for creating a board

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BoardFilterJQL** | **string** | Takes in a JQL string to create a new filter. If no value is provided, it&#39;ll default to a JQL filter for the project creating | [optional] 
**CardColorStrategy** | **string** | Card color settings of the board | [optional] 
**CardLayout** | [**CardLayout**](CardLayout.md) |  | [optional] 
**CardLayouts** | [**List&lt;CardLayoutField&gt;**](CardLayoutField.md) | Card layout settings of the board | [optional] 
**Columns** | [**List&lt;BoardColumnPayload&gt;**](BoardColumnPayload.md) | The columns of the board | [optional] 
**Features** | [**List&lt;BoardFeaturePayload&gt;**](BoardFeaturePayload.md) | Feature settings for the board | [optional] 
**Name** | **string** | The name of the board | [optional] 
**Pcri** | [**ProjectCreateResourceIdentifier**](ProjectCreateResourceIdentifier.md) |  | [optional] 
**QuickFilters** | [**List&lt;QuickFilterPayload&gt;**](QuickFilterPayload.md) | The quick filters for the board. | [optional] 
**SupportsSprint** | **bool** | Whether sprints are supported on the board | [optional] [default to true]
**Swimlanes** | [**SwimlanesPayload**](SwimlanesPayload.md) |  | [optional] 
**WorkingDaysConfig** | [**WorkingDaysConfig**](WorkingDaysConfig.md) |  | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

