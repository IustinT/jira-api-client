# Atlassian.Model.GetPlanResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **long** | The plan ID. | 
**Scheduling** | [**GetSchedulingResponse**](GetSchedulingResponse.md) | The scheduling settings for the plan. | 
**Status** | **string** | The plan status. This is \&quot;Active\&quot;, \&quot;Trashed\&quot; or \&quot;Archived\&quot;. | 
**CrossProjectReleases** | [**List&lt;GetCrossProjectReleaseResponse&gt;**](GetCrossProjectReleaseResponse.md) | The cross-project releases included in the plan. | [optional] 
**CustomFields** | [**List&lt;GetCustomFieldResponse&gt;**](GetCustomFieldResponse.md) | The custom fields for the plan. | [optional] 
**ExclusionRules** | [**GetExclusionRulesResponse**](GetExclusionRulesResponse.md) | The exclusion rules for the plan. | [optional] 
**IssueSources** | [**List&lt;GetIssueSourceResponse&gt;**](GetIssueSourceResponse.md) | The issue sources included in the plan. | [optional] 
**LastSaved** | **string** | The date when the plan was last saved in UTC. | [optional] 
**LeadAccountId** | **string** | The account ID of the plan lead. | [optional] 
**Name** | **string** | The plan name. | [optional] 
**Permissions** | [**List&lt;GetPermissionResponse&gt;**](GetPermissionResponse.md) | The permissions for the plan. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

