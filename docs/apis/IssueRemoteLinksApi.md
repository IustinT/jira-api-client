# Atlassian.Api.IssueRemoteLinksApi

All URIs are relative to *https://your-domain.atlassian.net*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**CreateOrUpdateRemoteIssueLink**](IssueRemoteLinksApi.md#createorupdateremoteissuelink) | **POST** /rest/api/3/issue/{issueIdOrKey}/remotelink | Create or update remote issue link |
| [**DeleteRemoteIssueLinkByGlobalId**](IssueRemoteLinksApi.md#deleteremoteissuelinkbyglobalid) | **DELETE** /rest/api/3/issue/{issueIdOrKey}/remotelink | Delete remote issue link by global ID |
| [**DeleteRemoteIssueLinkById**](IssueRemoteLinksApi.md#deleteremoteissuelinkbyid) | **DELETE** /rest/api/3/issue/{issueIdOrKey}/remotelink/{linkId} | Delete remote issue link by ID |
| [**GetRemoteIssueLinkById**](IssueRemoteLinksApi.md#getremoteissuelinkbyid) | **GET** /rest/api/3/issue/{issueIdOrKey}/remotelink/{linkId} | Get remote issue link by ID |
| [**GetRemoteIssueLinks**](IssueRemoteLinksApi.md#getremoteissuelinks) | **GET** /rest/api/3/issue/{issueIdOrKey}/remotelink | Get remote issue links |
| [**UpdateRemoteIssueLink**](IssueRemoteLinksApi.md#updateremoteissuelink) | **PUT** /rest/api/3/issue/{issueIdOrKey}/remotelink/{linkId} | Update remote issue link by ID |

<a id="createorupdateremoteissuelink"></a>
# **CreateOrUpdateRemoteIssueLink**
> RemoteIssueLinkIdentifies CreateOrUpdateRemoteIssueLink (string issueIdOrKey, RemoteIssueLinkRequest remoteIssueLinkRequest)

Create or update remote issue link

Creates or updates a remote issue link for an issue.  If a `globalId` is provided and a remote issue link with that global ID is found it is updated. Any fields without values in the request are set to null. Otherwise, the remote issue link is created.  This operation requires [issue linking to be active](https://confluence.atlassian.com/x/yoXKM).  This operation can be accessed anonymously.  **[Permissions](#permissions) required:**   *  *Browse projects* and *Link issues* [project permission](https://confluence.atlassian.com/x/yodKLg) for the project that the issue is in.  *  If [issue-level security](https://confluence.atlassian.com/x/J4lKLg) is configured, issue-level security permission to view the issue.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **issueIdOrKey** | **string** | The ID or key of the issue. |  |
| **remoteIssueLinkRequest** | [**RemoteIssueLinkRequest**](RemoteIssueLinkRequest.md) |  |  |

### Return type

[**RemoteIssueLinkIdentifies**](RemoteIssueLinkIdentifies.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the remote issue link is updated. |  -  |
| **201** | Returned if the remote issue link is created. |  -  |
| **400** | Returned if the request is invalid. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have permission to link issues. |  -  |
| **404** | Returned if the issue is not found or the user does not have permission to view the issue. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="deleteremoteissuelinkbyglobalid"></a>
# **DeleteRemoteIssueLinkByGlobalId**
> void DeleteRemoteIssueLinkByGlobalId (string issueIdOrKey, string globalId)

Delete remote issue link by global ID

Deletes the remote issue link from the issue using the link's global ID. Where the global ID includes reserved URL characters these must be escaped in the request. For example, pass `system=http://www.mycompany.com/support&id=1` as `system%3Dhttp%3A%2F%2Fwww.mycompany.com%2Fsupport%26id%3D1`.  This operation requires [issue linking to be active](https://confluence.atlassian.com/x/yoXKM).  This operation can be accessed anonymously.  **[Permissions](#permissions) required:**   *  *Browse projects* and *Link issues* [project permission](https://confluence.atlassian.com/x/yodKLg) for the project that the issue is in.  *  If [issue-level security](https://confluence.atlassian.com/x/J4lKLg) is implemented, issue-level security permission to view the issue.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **issueIdOrKey** | **string** | The ID or key of the issue. |  |
| **globalId** | **string** | The global ID of a remote issue link. |  |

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
| **204** | Returned if the request is successful. |  -  |
| **400** | Returned if a global ID isn&#39;t provided. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have permission to link issues. |  -  |
| **404** | Returned if the issue or remote issue link is not found or the user does not have permission to view the issue. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="deleteremoteissuelinkbyid"></a>
# **DeleteRemoteIssueLinkById**
> void DeleteRemoteIssueLinkById (string issueIdOrKey, string linkId)

Delete remote issue link by ID

Deletes a remote issue link from an issue.  This operation requires [issue linking to be active](https://confluence.atlassian.com/x/yoXKM).  This operation can be accessed anonymously.  **[Permissions](#permissions) required:**   *  *Browse projects*, *Edit issues*, and *Link issues* [project permission](https://confluence.atlassian.com/x/yodKLg) for the project that the issue is in.  *  If [issue-level security](https://confluence.atlassian.com/x/J4lKLg) is configured, issue-level security permission to view the issue.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **issueIdOrKey** | **string** | The ID or key of the issue. |  |
| **linkId** | **string** | The ID of a remote issue link. |  |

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
| **204** | Returned if the request is successful. |  -  |
| **400** | Returned if the link ID is invalid or the remote issue link does not belong to the issue. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have permission to link issues. |  -  |
| **404** | Returned if the issue or remote issue link is not found or the user does not have permission to view the issue. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getremoteissuelinkbyid"></a>
# **GetRemoteIssueLinkById**
> RemoteIssueLink GetRemoteIssueLinkById (string issueIdOrKey, string linkId)

Get remote issue link by ID

Returns a remote issue link for an issue.  This operation requires [issue linking to be active](https://confluence.atlassian.com/x/yoXKM).  This operation can be accessed anonymously.  **[Permissions](#permissions) required:**   *  *Browse projects* [project permission](https://confluence.atlassian.com/x/yodKLg) for the project that the issue is in.  *  If [issue-level security](https://confluence.atlassian.com/x/J4lKLg) is configured, issue-level security permission to view the issue.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **issueIdOrKey** | **string** | The ID or key of the issue. |  |
| **linkId** | **string** | The ID of the remote issue link. |  |

### Return type

[**RemoteIssueLink**](RemoteIssueLink.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if the link ID is invalid or the remote issue link does not belong to the issue. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if issue linking is disabled. |  -  |
| **404** | Returned if the issue or remote issue link is not found or the user does not have permission to view the issue. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getremoteissuelinks"></a>
# **GetRemoteIssueLinks**
> GetRemoteIssueLinks200Response GetRemoteIssueLinks (string issueIdOrKey, string globalId = null)

Get remote issue links

Returns the remote issue links for an issue. When a remote issue link global ID is provided the record with that global ID is returned, otherwise all remote issue links are returned. Where a global ID includes reserved URL characters these must be escaped in the request. For example, pass `system=http://www.mycompany.com/support&id=1` as `system%3Dhttp%3A%2F%2Fwww.mycompany.com%2Fsupport%26id%3D1`.  This operation requires [issue linking to be active](https://confluence.atlassian.com/x/yoXKM).  This operation can be accessed anonymously.  **[Permissions](#permissions) required:**   *  *Browse projects* [project permission](https://confluence.atlassian.com/x/yodKLg) for the project that the issue is in.  *  If [issue-level security](https://confluence.atlassian.com/x/J4lKLg) is configured, issue-level security permission to view the issue.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **issueIdOrKey** | **string** | The ID or key of the issue. |  |
| **globalId** | **string** | The global ID of the remote issue link. | [optional]  |

### Return type

[**GetRemoteIssueLinks200Response**](GetRemoteIssueLinks200Response.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. A single RemoteIssueLink will be returned when specifying &#x60;globalId&#x60;, otherwise an array of RemoteIssueLink is returned. |  -  |
| **400** | Returned if the request is invalid. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if issue linking is disabled. |  -  |
| **404** | Returned if the issue or remote issue link is not found or the user does not have permission to view the issue. |  -  |
| **413** | Returned if the per-issue limit for remote links has been breached. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="updateremoteissuelink"></a>
# **UpdateRemoteIssueLink**
> Object UpdateRemoteIssueLink (string issueIdOrKey, string linkId, RemoteIssueLinkRequest remoteIssueLinkRequest)

Update remote issue link by ID

Updates a remote issue link for an issue.  Note: Fields without values in the request are set to null.  This operation requires [issue linking to be active](https://confluence.atlassian.com/x/yoXKM).  This operation can be accessed anonymously.  **[Permissions](#permissions) required:**   *  *Browse projects* and *Link issues* [project permission](https://confluence.atlassian.com/x/yodKLg) for the project that the issue is in.  *  If [issue-level security](https://confluence.atlassian.com/x/J4lKLg) is configured, issue-level security permission to view the issue.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **issueIdOrKey** | **string** | The ID or key of the issue. |  |
| **linkId** | **string** | The ID of the remote issue link. |  |
| **remoteIssueLinkRequest** | [**RemoteIssueLinkRequest**](RemoteIssueLinkRequest.md) |  |  |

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
| **400** | Returned if:   *  the link ID is invalid.  *  the remote issue link does not belong to the issue.  *  the request body is invalid. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have permission to link issues. |  -  |
| **404** | Returned if the issue or remote issue link is not found or the user does not have permission to view the issue. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

