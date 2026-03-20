# Atlassian.Model.PrioritySchemeWithPaginatedPrioritiesAndProjects
A priority scheme with paginated priorities and projects.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The ID of the priority scheme. | 
**Name** | **string** | The name of the priority scheme | 
**Default** | **bool** |  | [optional] 
**DefaultPriorityId** | **string** | The ID of the default issue priority. | [optional] 
**Description** | **string** | The description of the priority scheme | [optional] 
**IsDefault** | **bool** |  | [optional] 
**Priorities** | [**PageBeanPriorityWithSequence**](PageBeanPriorityWithSequence.md) | The paginated list of priorities. | [optional] 
**Projects** | [**PageBeanProjectDetails**](PageBeanProjectDetails.md) | The paginated list of projects. | [optional] 
**Self** | **string** | The URL of the priority scheme. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

