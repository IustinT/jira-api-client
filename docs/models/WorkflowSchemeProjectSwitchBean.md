# Atlassian.Model.WorkflowSchemeProjectSwitchBean
Request to switch a project's workflow scheme

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MappingsByIssueTypeOverride** | [**List&lt;MappingsByIssueTypeOverride&gt;**](MappingsByIssueTypeOverride.md) | The mappings for migrating issues from old statuses to new statuses when switching from one workflow scheme to another. This field is required if any statuses in the current project&#39;s workflows would no longer exist in the target workflow scheme. Each mapping defines how to update issues from an old status to the corresponding new status in the issue’s new workflow. | [optional] 
**ProjectId** | **string** | The ID of the project to switch the workflow scheme for | [optional] 
**TargetSchemeId** | **string** | The ID of the target workflow scheme to switch to | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

