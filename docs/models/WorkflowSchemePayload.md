# Atlassian.Model.WorkflowSchemePayload
The payload for creating a workflow scheme. See https://www.atlassian.com/software/jira/guides/workflows/overview\\#what-is-a-jira-workflow-scheme

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DefaultWorkflow** | [**ProjectCreateResourceIdentifier**](ProjectCreateResourceIdentifier.md) |  | [optional] 
**Description** | **string** | The description of the workflow scheme | [optional] 
**ExplicitMappings** | [**Dictionary&lt;string, ProjectCreateResourceIdentifier&gt;**](ProjectCreateResourceIdentifier.md) | Association between issuetypes and workflows | [optional] 
**Name** | **string** | The name of the workflow scheme | [optional] 
**OnConflict** | **string** | The strategy to use if there is a conflict with another workflow scheme | [optional] 
**Pcri** | [**ProjectCreateResourceIdentifier**](ProjectCreateResourceIdentifier.md) |  | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

