# Atlassian.Api.StatusApi

All URIs are relative to *https://your-domain.atlassian.net*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**CreateStatuses**](StatusApi.md#createstatuses) | **POST** /rest/api/3/statuses | Bulk create statuses |
| [**DeleteStatusesById**](StatusApi.md#deletestatusesbyid) | **DELETE** /rest/api/3/statuses | Bulk delete Statuses |
| [**GetProjectIssueTypeUsagesForStatus**](StatusApi.md#getprojectissuetypeusagesforstatus) | **GET** /rest/api/3/statuses/{statusId}/project/{projectId}/issueTypeUsages | Get issue type usages by status and project |
| [**GetProjectUsagesForStatus**](StatusApi.md#getprojectusagesforstatus) | **GET** /rest/api/3/statuses/{statusId}/projectUsages | Get project usages by status |
| [**GetStatusesById**](StatusApi.md#getstatusesbyid) | **GET** /rest/api/3/statuses | Bulk get statuses |
| [**GetStatusesByName**](StatusApi.md#getstatusesbyname) | **GET** /rest/api/3/statuses/byNames | Bulk get statuses by name |
| [**GetWorkflowUsagesForStatus**](StatusApi.md#getworkflowusagesforstatus) | **GET** /rest/api/3/statuses/{statusId}/workflowUsages | Get workflow usages by status |
| [**Search**](StatusApi.md#search) | **GET** /rest/api/3/statuses/search | Search statuses paginated |
| [**UpdateStatuses**](StatusApi.md#updatestatuses) | **PUT** /rest/api/3/statuses | Bulk update statuses |

<a id="createstatuses"></a>
# **CreateStatuses**
> List&lt;JiraStatus&gt; CreateStatuses (StatusCreateRequest statusCreateRequest)

Bulk create statuses

Creates statuses for a global or project scope.  **[Permissions](#permissions) required:**   *  *Administer projects* [project permission.](https://confluence.atlassian.com/x/yodKLg)  *  *Administer Jira* [project permission.](https://confluence.atlassian.com/x/yodKLg)


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **statusCreateRequest** | [**StatusCreateRequest**](StatusCreateRequest.md) | Details of the statuses being created and their scope. |  |

### Return type

[**List&lt;JiraStatus&gt;**](JiraStatus.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if the request is not valid. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing, or the caller doesn&#39;t have permissions to perform the operation. |  -  |
| **409** | Returned if another workflow configuration update task is ongoing. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="deletestatusesbyid"></a>
# **DeleteStatusesById**
> Object DeleteStatusesById (List<string> id)

Bulk delete Statuses

Deletes statuses by ID.  **[Permissions](#permissions) required:**   *  *Administer projects* [project permission.](https://confluence.atlassian.com/x/yodKLg)  *  *Administer Jira* [project permission.](https://confluence.atlassian.com/x/yodKLg)


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **id** | [**List&lt;string&gt;**](string.md) | The list of status IDs. To include multiple IDs, provide an ampersand-separated list. For example, id&#x3D;10000&amp;id&#x3D;10001.  Min items &#x60;1&#x60;, Max items &#x60;50&#x60; |  |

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
| **400** | Returned if the request is not valid. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing, or the caller doesn&#39;t have permissions to perform the operation. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getprojectissuetypeusagesforstatus"></a>
# **GetProjectIssueTypeUsagesForStatus**
> StatusProjectIssueTypeUsageDTO GetProjectIssueTypeUsagesForStatus (string statusId, string projectId, string nextPageToken = null, int maxResults = null)

Get issue type usages by status and project

Returns a page of issue types in a project using a given status.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **statusId** | **string** | The statusId to fetch issue type usages for |  |
| **projectId** | **string** | The projectId to fetch issue type usages for |  |
| **nextPageToken** | **string** | The cursor for pagination | [optional]  |
| **maxResults** | **int** | The maximum number of results to return. Must be an integer between 1 and 200. | [optional] [default to 50] |

### Return type

[**StatusProjectIssueTypeUsageDTO**](StatusProjectIssueTypeUsageDTO.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if the request is not valid. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing, or the caller doesn&#39;t have permissions to perform the operation. |  -  |
| **404** | Returned if the status with the given ID does not exist. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getprojectusagesforstatus"></a>
# **GetProjectUsagesForStatus**
> StatusProjectUsageDTO GetProjectUsagesForStatus (string statusId, string nextPageToken = null, int maxResults = null)

Get project usages by status

Returns a page of projects using a given status.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **statusId** | **string** | The statusId to fetch project usages for |  |
| **nextPageToken** | **string** | The cursor for pagination | [optional]  |
| **maxResults** | **int** | The maximum number of results to return. Must be an integer between 1 and 200. | [optional] [default to 50] |

### Return type

[**StatusProjectUsageDTO**](StatusProjectUsageDTO.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if the request is not valid. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing, or the caller doesn&#39;t have permissions to perform the operation. |  -  |
| **404** | Returned if the status with the given ID does not exist. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getstatusesbyid"></a>
# **GetStatusesById**
> List&lt;JiraStatus&gt; GetStatusesById (List<string> id)

Bulk get statuses

Returns a list of the statuses specified by one or more status IDs.  **[Permissions](#permissions) required:**   *  *Administer projects* [project permission.](https://confluence.atlassian.com/x/yodKLg)  *  *Administer Jira* [project permission.](https://confluence.atlassian.com/x/yodKLg)


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **id** | [**List&lt;string&gt;**](string.md) | The list of status IDs. To include multiple IDs, provide an ampersand-separated list. For example, id&#x3D;10000&amp;id&#x3D;10001.  Min items &#x60;1&#x60;, Max items &#x60;50&#x60; |  |

### Return type

[**List&lt;JiraStatus&gt;**](JiraStatus.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if the request is not valid. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing, or the caller doesn&#39;t have permissions to perform the operation. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getstatusesbyname"></a>
# **GetStatusesByName**
> List&lt;JiraStatus&gt; GetStatusesByName (List<string> name, string projectId = null)

Bulk get statuses by name

Returns a list of the statuses specified by one or more status names.  **[Permissions](#permissions) required:**   *  *Administer projects* [project permission.](https://confluence.atlassian.com/x/yodKLg)  *  *Administer Jira* [project permission.](https://confluence.atlassian.com/x/yodKLg)  *  *Browse projects* [project permission.](https://confluence.atlassian.com/x/yodKLg)


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **name** | [**List&lt;string&gt;**](string.md) | The list of status names. To include multiple names, provide an ampersand-separated list. For example, name&#x3D;nameXX&amp;name&#x3D;nameYY.  Min items &#x60;1&#x60;, Max items &#x60;50&#x60; |  |
| **projectId** | **string** | The project the status is part of or null for global statuses. | [optional]  |

### Return type

[**List&lt;JiraStatus&gt;**](JiraStatus.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if the request is not valid. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing, or the caller doesn&#39;t have permissions to perform the operation. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getworkflowusagesforstatus"></a>
# **GetWorkflowUsagesForStatus**
> StatusWorkflowUsageDTO GetWorkflowUsagesForStatus (string statusId, string nextPageToken = null, int maxResults = null)

Get workflow usages by status

Returns a page of workflows using a given status.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **statusId** | **string** | The statusId to fetch workflow usages for |  |
| **nextPageToken** | **string** | The cursor for pagination | [optional]  |
| **maxResults** | **int** | The maximum number of results to return. Must be an integer between 1 and 200. | [optional] [default to 50] |

### Return type

[**StatusWorkflowUsageDTO**](StatusWorkflowUsageDTO.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if the request is not valid. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing, or the caller doesn&#39;t have permissions to perform the operation. |  -  |
| **404** | Returned if the status with the given ID does not exist. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="search"></a>
# **Search**
> PageOfStatuses Search (string projectId = null, long startAt = null, int maxResults = null, string searchString = null, string statusCategory = null)

Search statuses paginated

Returns a [paginated](https://developer.atlassian.com/cloud/jira/platform/rest/v3/intro/#pagination) list of statuses that match a search on name or project.  **[Permissions](#permissions) required:**   *  *Administer projects* [project permission.](https://confluence.atlassian.com/x/yodKLg)  *  *Administer Jira* [project permission.](https://confluence.atlassian.com/x/yodKLg)


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **projectId** | **string** | The project the status is part of or null for global statuses. | [optional]  |
| **startAt** | **long** | The index of the first item to return in a page of results (page offset). | [optional] [default to 0] |
| **maxResults** | **int** | The maximum number of items to return per page. | [optional] [default to 200] |
| **searchString** | **string** | Term to match status names against or null to search for all statuses in the search scope. | [optional]  |
| **statusCategory** | **string** | Category of the status to filter by. The supported values are: &#x60;TODO&#x60;, &#x60;IN_PROGRESS&#x60;, and &#x60;DONE&#x60;. | [optional]  |

### Return type

[**PageOfStatuses**](PageOfStatuses.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if the request is not valid. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing, or the caller doesn&#39;t have permissions to perform the operation. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="updatestatuses"></a>
# **UpdateStatuses**
> Object UpdateStatuses (StatusUpdateRequest statusUpdateRequest)

Bulk update statuses

Updates statuses by ID.  **[Permissions](#permissions) required:**   *  *Administer projects* [project permission.](https://confluence.atlassian.com/x/yodKLg)  *  *Administer Jira* [project permission.](https://confluence.atlassian.com/x/yodKLg)


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **statusUpdateRequest** | [**StatusUpdateRequest**](StatusUpdateRequest.md) | The list of statuses that will be updated. |  |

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
| **401** | Returned if the authentication credentials are incorrect or missing, or the caller doesn&#39;t have permissions to perform the operation. |  -  |
| **409** | Returned if another workflow configuration update task is ongoing. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

