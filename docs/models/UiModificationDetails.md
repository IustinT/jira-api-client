# Atlassian.Model.UiModificationDetails
The details of a UI modification.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The ID of the UI modification. | [readonly] 
**Name** | **string** | The name of the UI modification. The maximum length is 255 characters. | [readonly] 
**Self** | **string** | The URL of the UI modification. | [readonly] 
**Contexts** | [**List&lt;UiModificationContextDetails&gt;**](UiModificationContextDetails.md) | List of contexts of the UI modification. The maximum number of contexts is 1000. | [optional] [readonly] 
**Data** | **string** | The data of the UI modification. The maximum size of the data is 50000 characters. | [optional] [readonly] 
**Description** | **string** | The description of the UI modification. The maximum length is 255 characters. | [optional] [readonly] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

