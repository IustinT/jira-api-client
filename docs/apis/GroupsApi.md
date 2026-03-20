# Atlassian.Api.GroupsApi

All URIs are relative to *https://your-domain.atlassian.net*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**AddUserToGroup**](GroupsApi.md#addusertogroup) | **POST** /rest/api/3/group/user | Add user to group |
| [**BulkGetGroups**](GroupsApi.md#bulkgetgroups) | **GET** /rest/api/3/group/bulk | Bulk get groups |
| [**CreateGroup**](GroupsApi.md#creategroup) | **POST** /rest/api/3/group | Create group |
| [**FindGroups**](GroupsApi.md#findgroups) | **GET** /rest/api/3/groups/picker | Find groups |
| [**GetGroup**](GroupsApi.md#getgroup) | **GET** /rest/api/3/group | Get group |
| [**GetUsersFromGroup**](GroupsApi.md#getusersfromgroup) | **GET** /rest/api/3/group/member | Get users from group |
| [**RemoveGroup**](GroupsApi.md#removegroup) | **DELETE** /rest/api/3/group | Remove group |
| [**RemoveUserFromGroup**](GroupsApi.md#removeuserfromgroup) | **DELETE** /rest/api/3/group/user | Remove user from group |

<a id="addusertogroup"></a>
# **AddUserToGroup**
> Group AddUserToGroup (UpdateUserToGroupBean updateUserToGroupBean, string groupname = null, string groupId = null)

Add user to group

Adds a user to a group.  **[Permissions](#permissions) required:** Site administration (that is, member of the *site-admin* [group](https://confluence.atlassian.com/x/24xjL)).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **updateUserToGroupBean** | [**UpdateUserToGroupBean**](UpdateUserToGroupBean.md) | The user to add to the group. |  |
| **groupname** | **string** | As a group&#39;s name can change, use of &#x60;groupId&#x60; is recommended to identify a group.   The name of the group. This parameter cannot be used with the &#x60;groupId&#x60; parameter. | [optional]  |
| **groupId** | **string** | The ID of the group. This parameter cannot be used with the &#x60;groupName&#x60; parameter. | [optional]  |

### Return type

[**Group**](Group.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Returned if the request is successful. |  -  |
| **400** | Returned if:   *  &#x60;groupname&#x60; is not provided.  *  &#x60;accountId&#x60; is missing. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing from the request. |  -  |
| **403** | Returned if the calling user does not have the necessary permission. |  -  |
| **404** | Returned if the group or user are not found. |  -  |
| **429** | Returned if rate limiting is being enforced. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="bulkgetgroups"></a>
# **BulkGetGroups**
> PageBeanGroupDetails BulkGetGroups (long startAt = null, int maxResults = null, List<string> groupId = null, List<string> groupName = null, string accessType = null, string applicationKey = null)

Bulk get groups

Returns a [paginated](#pagination) list of groups.  **[Permissions](#permissions) required:** *Browse users and groups* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **startAt** | **long** | The index of the first item to return in a page of results (page offset). | [optional] [default to 0] |
| **maxResults** | **int** | The maximum number of items to return per page. | [optional] [default to 50] |
| **groupId** | [**List&lt;string&gt;**](string.md) | The ID of a group. To specify multiple IDs, pass multiple &#x60;groupId&#x60; parameters. For example, &#x60;groupId&#x3D;5b10a2844c20165700ede21g&amp;groupId&#x3D;5b10ac8d82e05b22cc7d4ef5&#x60;. | [optional]  |
| **groupName** | [**List&lt;string&gt;**](string.md) | The name of a group. To specify multiple names, pass multiple &#x60;groupName&#x60; parameters. For example, &#x60;groupName&#x3D;administrators&amp;groupName&#x3D;jira-software-users&#x60;. | [optional]  |
| **accessType** | **string** | The access level of a group. Valid values: &#39;site-admin&#39;, &#39;admin&#39;, &#39;user&#39;. | [optional]  |
| **applicationKey** | **string** | The application key of the product user groups to search for. Valid values: &#39;jira-servicedesk&#39;, &#39;jira-software&#39;, &#39;jira-product-discovery&#39;, &#39;jira-core&#39;. | [optional]  |

### Return type

[**PageBeanGroupDetails**](PageBeanGroupDetails.md)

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
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have the necessary permission. |  -  |
| **500** | Returned if the group with the given access level can&#39;t be retrieved. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="creategroup"></a>
# **CreateGroup**
> Group CreateGroup (AddGroupBean addGroupBean)

Create group

Creates a group.  **[Permissions](#permissions) required:** Site administration (that is, member of the *site-admin* [group](https://confluence.atlassian.com/x/24xjL)).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **addGroupBean** | [**AddGroupBean**](AddGroupBean.md) | The name of the group. |  |

### Return type

[**Group**](Group.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Returned if the request is successful. |  -  |
| **400** | Returned if group name is not specified or the group name is in use. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have the necessary permission. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="findgroups"></a>
# **FindGroups**
> FoundGroups FindGroups (string accountId = null, string query = null, List<string> exclude = null, List<string> excludeId = null, int maxResults = null, bool caseInsensitive = null, string userName = null)

Find groups

Returns a list of groups whose names contain a query string. A list of group names can be provided to exclude groups from the results.  The primary use case for this resource is to populate a group picker suggestions list. To this end, the returned object includes the `html` field where the matched query term is highlighted in the group name with the HTML strong tag. Also, the groups list is wrapped in a response object that contains a header for use in the picker, specifically *Showing X of Y matching groups*.  The list returns with the groups sorted. If no groups match the list criteria, an empty list is returned.  This operation can be accessed anonymously.  **[Permissions](#permissions) required:** *Browse projects* [project permission](https://confluence.atlassian.com/x/yodKLg). Anonymous calls and calls by users without the required permission return an empty list.  *Browse users and groups* [global permission](https://confluence.atlassian.com/x/x4dKLg). Without this permission, calls where query is not an exact match to an existing group will return an empty list.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **accountId** | **string** | This parameter is deprecated, setting it does not affect the results. To find groups containing a particular user, use [Get user groups](#api-rest-api-3-user-groups-get). | [optional]  |
| **query** | **string** | The string to find in group names. | [optional]  |
| **exclude** | [**List&lt;string&gt;**](string.md) | As a group&#39;s name can change, use of &#x60;excludeGroupIds&#x60; is recommended to identify a group.   A group to exclude from the result. To exclude multiple groups, provide an ampersand-separated list. For example, &#x60;exclude&#x3D;group1&amp;exclude&#x3D;group2&#x60;. This parameter cannot be used with the &#x60;excludeGroupIds&#x60; parameter. | [optional]  |
| **excludeId** | [**List&lt;string&gt;**](string.md) | A group ID to exclude from the result. To exclude multiple groups, provide an ampersand-separated list. For example, &#x60;excludeId&#x3D;group1-id&amp;excludeId&#x3D;group2-id&#x60;. This parameter cannot be used with the &#x60;excludeGroups&#x60; parameter. | [optional]  |
| **maxResults** | **int** | The maximum number of groups to return. The maximum number of groups that can be returned is limited by the system property &#x60;jira.ajax.autocomplete.limit&#x60;. | [optional]  |
| **caseInsensitive** | **bool** | Whether the search for groups should be case insensitive. | [optional] [default to false] |
| **userName** | **string** | This parameter is no longer available. See the [deprecation notice](https://developer.atlassian.com/cloud/jira/platform/deprecation-notice-user-privacy-api-migration-guide/) for details. | [optional]  |

### Return type

[**FoundGroups**](FoundGroups.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getgroup"></a>
# **GetGroup**
> Group GetGroup (string groupname = null, string groupId = null, string expand = null)

Get group

This operation is deprecated, use [`group/member`](#api-rest-api-3-group-member-get).  Returns all users in a group.  **[Permissions](#permissions) required:** either of:   *  *Browse users and groups* [global permission](https://confluence.atlassian.com/x/x4dKLg).  *  *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **groupname** | **string** | As a group&#39;s name can change, use of &#x60;groupId&#x60; is recommended to identify a group.   The name of the group. This parameter cannot be used with the &#x60;groupId&#x60; parameter. | [optional]  |
| **groupId** | **string** | The ID of the group. This parameter cannot be used with the &#x60;groupName&#x60; parameter. | [optional]  |
| **expand** | **string** | List of fields to expand. | [optional]  |

### Return type

[**Group**](Group.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if the group name is not specified. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the calling user does not have the Administer Jira global permission. |  -  |
| **404** | Returned if the group is not found. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getusersfromgroup"></a>
# **GetUsersFromGroup**
> PageBeanUserDetails GetUsersFromGroup (string groupname = null, string groupId = null, bool includeInactiveUsers = null, long startAt = null, int maxResults = null)

Get users from group

Returns a [paginated](#pagination) list of all users in a group.  Note that users are ordered by username, however the username is not returned in the results due to privacy reasons.  **[Permissions](#permissions) required:** either of:   *  *Browse users and groups* [global permission](https://confluence.atlassian.com/x/x4dKLg).  *  *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **groupname** | **string** | As a group&#39;s name can change, use of &#x60;groupId&#x60; is recommended to identify a group.   The name of the group. This parameter cannot be used with the &#x60;groupId&#x60; parameter. | [optional]  |
| **groupId** | **string** | The ID of the group. This parameter cannot be used with the &#x60;groupName&#x60; parameter. | [optional]  |
| **includeInactiveUsers** | **bool** | Include inactive users. | [optional] [default to false] |
| **startAt** | **long** | The index of the first item to return in a page of results (page offset). | [optional] [default to 0] |
| **maxResults** | **int** | The maximum number of items to return per page (number should be between 1 and 50). | [optional] [default to 50] |

### Return type

[**PageBeanUserDetails**](PageBeanUserDetails.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if the group name is not specified. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the calling user does not have the Administer Jira global permission. |  -  |
| **404** | Returned if the group is not found. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="removegroup"></a>
# **RemoveGroup**
> void RemoveGroup (string groupname = null, string groupId = null, string swapGroup = null, string swapGroupId = null)

Remove group

Deletes a group.  **[Permissions](#permissions) required:** Site administration (that is, member of the *site-admin* strategic [group](https://confluence.atlassian.com/x/24xjL)).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **groupname** | **string** |  | [optional]  |
| **groupId** | **string** | The ID of the group. This parameter cannot be used with the &#x60;groupname&#x60; parameter. | [optional]  |
| **swapGroup** | **string** | As a group&#39;s name can change, use of &#x60;swapGroupId&#x60; is recommended to identify a group.   The group to transfer restrictions to. Only comments and worklogs are transferred. If restrictions are not transferred, comments and worklogs are inaccessible after the deletion. This parameter cannot be used with the &#x60;swapGroupId&#x60; parameter. | [optional]  |
| **swapGroupId** | **string** | The ID of the group to transfer restrictions to. Only comments and worklogs are transferred. If restrictions are not transferred, comments and worklogs are inaccessible after the deletion. This parameter cannot be used with the &#x60;swapGroup&#x60; parameter. | [optional]  |

### Return type

void (empty response body)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if the group name is not specified. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing from the request. |  -  |
| **403** | Returned if the user does not have the necessary permission. |  -  |
| **404** | Returned if the group is not found. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="removeuserfromgroup"></a>
# **RemoveUserFromGroup**
> void RemoveUserFromGroup (string accountId, string groupname = null, string groupId = null, string username = null)

Remove user from group

Removes a user from a group.  **[Permissions](#permissions) required:** Site administration (that is, member of the *site-admin* [group](https://confluence.atlassian.com/x/24xjL)).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **accountId** | **string** | The account ID of the user, which uniquely identifies the user across all Atlassian products. For example, *5b10ac8d82e05b22cc7d4ef5*. |  |
| **groupname** | **string** | As a group&#39;s name can change, use of &#x60;groupId&#x60; is recommended to identify a group.   The name of the group. This parameter cannot be used with the &#x60;groupId&#x60; parameter. | [optional]  |
| **groupId** | **string** | The ID of the group. This parameter cannot be used with the &#x60;groupName&#x60; parameter. | [optional]  |
| **username** | **string** | This parameter is no longer available. See the [deprecation notice](https://developer.atlassian.com/cloud/jira/platform/deprecation-notice-user-privacy-api-migration-guide/) for details. | [optional]  |

### Return type

void (empty response body)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if:   *  &#x60;groupName&#x60; is missing.  *  &#x60;accountId&#x60; is missing. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing from the request. |  -  |
| **403** | Returned if the user does not have the necessary permission. |  -  |
| **404** | Returned if the group or user are not found. |  -  |
| **429** | Returned if rate limiting is being enforced. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

