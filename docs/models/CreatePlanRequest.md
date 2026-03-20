# Atlassian.Model.CreatePlanRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IssueSources** | [**List&lt;CreateIssueSourceRequest&gt;**](CreateIssueSourceRequest.md) | The issue sources to include in the plan. | 
**Name** | **string** | The plan name. | 
**Scheduling** | [**CreateSchedulingRequest**](CreateSchedulingRequest.md) | The scheduling settings for the plan. | 
**CrossProjectReleases** | [**List&lt;CreateCrossProjectReleaseRequest&gt;**](CreateCrossProjectReleaseRequest.md) | The cross-project releases to include in the plan. | [optional] 
**CustomFields** | [**List&lt;CreateCustomFieldRequest&gt;**](CreateCustomFieldRequest.md) | The custom fields for the plan. | [optional] 
**ExclusionRules** | [**CreateExclusionRulesRequest**](CreateExclusionRulesRequest.md) | The exclusion rules for the plan. | [optional] 
**LeadAccountId** | **string** | The account ID of the plan lead. | [optional] 
**Permissions** | [**List&lt;CreatePermissionRequest&gt;**](CreatePermissionRequest.md) | The permissions for the plan. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

