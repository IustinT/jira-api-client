# Atlassian.Api.TeamsInPlanApi

All URIs are relative to *https://your-domain.atlassian.net*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**AddAtlassianTeam**](TeamsInPlanApi.md#addatlassianteam) | **POST** /rest/api/3/plans/plan/{planId}/team/atlassian | Add Atlassian team to plan |
| [**CreatePlanOnlyTeam**](TeamsInPlanApi.md#createplanonlyteam) | **POST** /rest/api/3/plans/plan/{planId}/team/planonly | Create plan-only team |
| [**DeletePlanOnlyTeam**](TeamsInPlanApi.md#deleteplanonlyteam) | **DELETE** /rest/api/3/plans/plan/{planId}/team/planonly/{planOnlyTeamId} | Delete plan-only team |
| [**GetAtlassianTeam**](TeamsInPlanApi.md#getatlassianteam) | **GET** /rest/api/3/plans/plan/{planId}/team/atlassian/{atlassianTeamId} | Get Atlassian team in plan |
| [**GetPlanOnlyTeam**](TeamsInPlanApi.md#getplanonlyteam) | **GET** /rest/api/3/plans/plan/{planId}/team/planonly/{planOnlyTeamId} | Get plan-only team |
| [**GetTeams**](TeamsInPlanApi.md#getteams) | **GET** /rest/api/3/plans/plan/{planId}/team | Get teams in plan paginated |
| [**RemoveAtlassianTeam**](TeamsInPlanApi.md#removeatlassianteam) | **DELETE** /rest/api/3/plans/plan/{planId}/team/atlassian/{atlassianTeamId} | Remove Atlassian team from plan |
| [**UpdateAtlassianTeam**](TeamsInPlanApi.md#updateatlassianteam) | **PUT** /rest/api/3/plans/plan/{planId}/team/atlassian/{atlassianTeamId} | Update Atlassian team in plan |
| [**UpdatePlanOnlyTeam**](TeamsInPlanApi.md#updateplanonlyteam) | **PUT** /rest/api/3/plans/plan/{planId}/team/planonly/{planOnlyTeamId} | Update plan-only team |

<a id="addatlassianteam"></a>
# **AddAtlassianTeam**
> Object AddAtlassianTeam (long planId, AddAtlassianTeamRequest addAtlassianTeamRequest)

Add Atlassian team to plan

Adds an existing Atlassian team to a plan and configures their plannning settings.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **planId** | **long** | The ID of the plan. |  |
| **addAtlassianTeamRequest** | [**AddAtlassianTeamRequest**](AddAtlassianTeamRequest.md) |  |  |

### Return type

**Object**

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Returned if the request is successful. |  -  |
| **400** | Returned if the request is not valid. |  -  |
| **401** | Returned if the user is not logged in. |  -  |
| **403** | Returned if the site has no premium edition of Jira or if the user does not have the Administer Jira global permission. |  -  |
| **404** | Returned if the plan or Atlassian team is not found. |  -  |
| **409** | Returned if the plan is not active. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="createplanonlyteam"></a>
# **CreatePlanOnlyTeam**
> long CreatePlanOnlyTeam (long planId, CreatePlanOnlyTeamRequest createPlanOnlyTeamRequest)

Create plan-only team

Creates a plan-only team and configures their planning settings.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **planId** | **long** | The ID of the plan. |  |
| **createPlanOnlyTeamRequest** | [**CreatePlanOnlyTeamRequest**](CreatePlanOnlyTeamRequest.md) |  |  |

### Return type

**long**

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Returned if the request is successful. |  -  |
| **400** | Returned if the request is not valid. |  -  |
| **401** | Returned if the user is not logged in. |  -  |
| **403** | Returned if the site has no premium edition of Jira or if the user does not have the Administer Jira global permission. |  -  |
| **404** | Returned if the plan is not found. |  -  |
| **409** | Returned if the plan is not active. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="deleteplanonlyteam"></a>
# **DeletePlanOnlyTeam**
> Object DeletePlanOnlyTeam (long planId, long planOnlyTeamId)

Delete plan-only team

Deletes a plan-only team and their planning settings.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **planId** | **long** | The ID of the plan. |  |
| **planOnlyTeamId** | **long** | The ID of the plan-only team. |  |

### Return type

**Object**

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Returned if the request is successful. |  -  |
| **401** | Returned if the user is not logged in. |  -  |
| **403** | Returned if the site has no premium edition of Jira or if the user does not have the Administer Jira global permission. |  -  |
| **404** | Returned if the plan or plan-only team is not found, or the plan-only team is not associated with the plan. |  -  |
| **409** | Returned if the plan is not active. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getatlassianteam"></a>
# **GetAtlassianTeam**
> GetAtlassianTeamResponse GetAtlassianTeam (long planId, string atlassianTeamId)

Get Atlassian team in plan

Returns planning settings for an Atlassian team in a plan.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **planId** | **long** | The ID of the plan. |  |
| **atlassianTeamId** | **string** | The ID of the Atlassian team. |  |

### Return type

[**GetAtlassianTeamResponse**](GetAtlassianTeamResponse.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **401** | Returned if the user is not logged in. |  -  |
| **403** | Returned if the site has no premium edition of Jira or if the user does not have the Administer Jira global permission. |  -  |
| **404** | Returned if the plan or Atlassian team is not found, or the Atlassian team is not associated with the plan. |  -  |
| **409** | Returned if the plan is not active. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getplanonlyteam"></a>
# **GetPlanOnlyTeam**
> GetPlanOnlyTeamResponse GetPlanOnlyTeam (long planId, long planOnlyTeamId)

Get plan-only team

Returns planning settings for a plan-only team.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **planId** | **long** | The ID of the plan. |  |
| **planOnlyTeamId** | **long** | The ID of the plan-only team. |  |

### Return type

[**GetPlanOnlyTeamResponse**](GetPlanOnlyTeamResponse.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **401** | Returned if the user is not logged in. |  -  |
| **403** | Returned if the site has no premium edition of Jira or if the user does not have the Administer Jira global permission. |  -  |
| **404** | Returned if the plan or plan-only team is not found, or the plan-only team is not associated with the plan. |  -  |
| **409** | Returned if the plan is not active. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getteams"></a>
# **GetTeams**
> PageWithCursorGetTeamResponseForPage GetTeams (long planId, string cursor = null, int maxResults = null)

Get teams in plan paginated

Returns a [paginated](#pagination) list of plan-only and Atlassian teams in a plan.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **planId** | **long** | The ID of the plan. |  |
| **cursor** | **string** | The cursor to start from. If not provided, the first page will be returned. | [optional] [default to &quot;&quot;] |
| **maxResults** | **int** | The maximum number of plan teams to return per page. The maximum value is 50. The default value is 50. | [optional] [default to 50] |

### Return type

[**PageWithCursorGetTeamResponseForPage**](PageWithCursorGetTeamResponseForPage.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **401** | Returned if the user is not logged in. |  -  |
| **403** | Returned if the site has no premium edition of Jira or if the user does not have the Administer Jira global permission. |  -  |
| **404** | Returned if the plan is not found. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="removeatlassianteam"></a>
# **RemoveAtlassianTeam**
> Object RemoveAtlassianTeam (long planId, string atlassianTeamId)

Remove Atlassian team from plan

Removes an Atlassian team from a plan and deletes their planning settings.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **planId** | **long** | The ID of the plan. |  |
| **atlassianTeamId** | **string** | The ID of the Atlassian team. |  |

### Return type

**Object**

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Returned if the request is successful. |  -  |
| **401** | Returned if the user is not logged in. |  -  |
| **403** | Returned if the site has no premium edition of Jira or if the user does not have the Administer Jira global permission. |  -  |
| **404** | Returned if the plan or Atlassian team is not found, or the Atlassian team is not associated with the plan. |  -  |
| **409** | Returned if the plan is not active. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="updateatlassianteam"></a>
# **UpdateAtlassianTeam**
> Object UpdateAtlassianTeam (long planId, string atlassianTeamId, Object body)

Update Atlassian team in plan

Updates any of the following planning settings of an Atlassian team in a plan using [JSON Patch](https://datatracker.ietf.org/doc/html/rfc6902).   *  planningStyle  *  issueSourceId  *  sprintLength  *  capacity  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).  *Note that \"add\" operations do not respect array indexes in target locations. Call the \"Get Atlassian team in plan\" endpoint to find out the order of array elements.*


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **planId** | **long** | The ID of the plan. |  |
| **atlassianTeamId** | **string** | The ID of the Atlassian team. |  |
| **body** | **Object** |  |  |

### Return type

**Object**

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json-patch+json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Returned if the request is successful. |  -  |
| **400** | Returned if the request is not valid. |  -  |
| **401** | Returned if the user is not logged in. |  -  |
| **403** | Returned if the site has no premium edition of Jira or if the user does not have the Administer Jira global permission. |  -  |
| **404** | Returned if the plan or Atlassian team is not found, or the Atlassian team is not associated with the plan. |  -  |
| **409** | Returned if the plan is not active. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="updateplanonlyteam"></a>
# **UpdatePlanOnlyTeam**
> Object UpdatePlanOnlyTeam (long planId, long planOnlyTeamId, Object body)

Update plan-only team

Updates any of the following planning settings of a plan-only team using [JSON Patch](https://datatracker.ietf.org/doc/html/rfc6902).   *  name  *  planningStyle  *  issueSourceId  *  sprintLength  *  capacity  *  memberAccountIds  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).  *Note that \"add\" operations do not respect array indexes in target locations. Call the \"Get plan-only team\" endpoint to find out the order of array elements.*


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **planId** | **long** | The ID of the plan. |  |
| **planOnlyTeamId** | **long** | The ID of the plan-only team. |  |
| **body** | **Object** |  |  |

### Return type

**Object**

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json-patch+json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Returned if the request is successful. |  -  |
| **400** | Returned if the request is not valid. |  -  |
| **401** | Returned if the user is not logged in. |  -  |
| **403** | Returned if the site has no premium edition of Jira or if the user does not have the Administer Jira global permission. |  -  |
| **404** | Returned if the plan or plan-only team is not found, or the plan-only team is not associated with the plan. |  -  |
| **409** | Returned if the plan is not active. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

