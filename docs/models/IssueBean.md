# Atlassian.Model.IssueBean
Details about an issue.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Changelog** | [**PageOfChangelogs**](PageOfChangelogs.md) | Details of changelogs associated with the issue. | [optional] [readonly] 
**Editmeta** | [**IssueUpdateMetadata**](IssueUpdateMetadata.md) | The metadata for the fields on the issue that can be amended. | [optional] [readonly] 
**Expand** | **string** | Expand options that include additional issue details in the response. | [optional] [readonly] 
**Fields** | **Dictionary&lt;string, Object&gt;** |  | [optional] 
**FieldsToInclude** | [**IncludedFields**](IncludedFields.md) |  | [optional] 
**Id** | **string** | The ID of the issue. | [optional] [readonly] 
**Key** | **string** | The key of the issue. | [optional] [readonly] 
**Names** | **Dictionary&lt;string, string&gt;** | The ID and name of each field present on the issue. | [optional] [readonly] 
**Operations** | [**Operations**](Operations.md) | The operations that can be performed on the issue. | [optional] [readonly] 
**Properties** | **Dictionary&lt;string, Object&gt;** | Details of the issue properties identified in the request. | [optional] [readonly] 
**RenderedFields** | **Dictionary&lt;string, Object&gt;** | The rendered value of each field present on the issue. | [optional] [readonly] 
**Schema** | [**Dictionary&lt;string, JsonTypeBean&gt;**](JsonTypeBean.md) | The schema describing each field present on the issue. | [optional] [readonly] 
**Self** | **string** | The URL of the issue details. | [optional] [readonly] 
**Transitions** | [**List&lt;IssueTransition&gt;**](IssueTransition.md) | The transitions that can be performed on the issue. | [optional] [readonly] 
**VersionedRepresentations** | **Dictionary&lt;string, Dictionary&lt;string, Object&gt;&gt;** | The versions of each field on the issue. | [optional] [readonly] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

