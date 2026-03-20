# Atlassian.Api.IssueNotificationSchemesApi

All URIs are relative to *https://your-domain.atlassian.net*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**AddNotifications**](IssueNotificationSchemesApi.md#addnotifications) | **PUT** /rest/api/3/notificationscheme/{id}/notification | Add notifications to notification scheme |
| [**CreateNotificationScheme**](IssueNotificationSchemesApi.md#createnotificationscheme) | **POST** /rest/api/3/notificationscheme | Create notification scheme |
| [**DeleteNotificationScheme**](IssueNotificationSchemesApi.md#deletenotificationscheme) | **DELETE** /rest/api/3/notificationscheme/{notificationSchemeId} | Delete notification scheme |
| [**GetNotificationScheme**](IssueNotificationSchemesApi.md#getnotificationscheme) | **GET** /rest/api/3/notificationscheme/{id} | Get notification scheme |
| [**GetNotificationSchemeToProjectMappings**](IssueNotificationSchemesApi.md#getnotificationschemetoprojectmappings) | **GET** /rest/api/3/notificationscheme/project | Get projects using notification schemes paginated |
| [**GetNotificationSchemes**](IssueNotificationSchemesApi.md#getnotificationschemes) | **GET** /rest/api/3/notificationscheme | Get notification schemes paginated |
| [**RemoveNotificationFromNotificationScheme**](IssueNotificationSchemesApi.md#removenotificationfromnotificationscheme) | **DELETE** /rest/api/3/notificationscheme/{notificationSchemeId}/notification/{notificationId} | Remove notification from notification scheme |
| [**UpdateNotificationScheme**](IssueNotificationSchemesApi.md#updatenotificationscheme) | **PUT** /rest/api/3/notificationscheme/{id} | Update notification scheme |

<a id="addnotifications"></a>
# **AddNotifications**
> Object AddNotifications (string id, AddNotificationsDetails addNotificationsDetails)

Add notifications to notification scheme

Adds notifications to a notification scheme. You can add up to 1000 notifications per request.  *Deprecated: The notification type `EmailAddress` is no longer supported in Cloud. Refer to the [changelog](https://developer.atlassian.com/cloud/jira/platform/changelog/#CHANGE-1031) for more details.*  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **id** | **string** | The ID of the notification scheme. |  |
| **addNotificationsDetails** | [**AddNotificationsDetails**](AddNotificationsDetails.md) |  |  |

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
| **400** | Returned if the request isn&#39;t valid. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user doesn&#39;t have the necessary permission. |  -  |
| **404** | Returned if the notification scheme isn&#39;t found. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="createnotificationscheme"></a>
# **CreateNotificationScheme**
> NotificationSchemeId CreateNotificationScheme (CreateNotificationSchemeDetails createNotificationSchemeDetails)

Create notification scheme

Creates a notification scheme with notifications. You can create up to 1000 notifications per request.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **createNotificationSchemeDetails** | [**CreateNotificationSchemeDetails**](CreateNotificationSchemeDetails.md) |  |  |

### Return type

[**NotificationSchemeId**](NotificationSchemeId.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Returned if the request is successful. |  -  |
| **400** | Returned if the request isn&#39;t valid. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user doesn&#39;t have the necessary permission. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="deletenotificationscheme"></a>
# **DeleteNotificationScheme**
> Object DeleteNotificationScheme (string notificationSchemeId)

Delete notification scheme

Deletes a notification scheme.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **notificationSchemeId** | **string** | The ID of the notification scheme. |  |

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
| **400** | Returned if the request isn&#39;t valid. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user doesn&#39;t have the necessary permission. |  -  |
| **404** | Returned if the notification scheme isn&#39;t found. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getnotificationscheme"></a>
# **GetNotificationScheme**
> NotificationScheme GetNotificationScheme (long id, string expand = null)

Get notification scheme

Returns a [notification scheme](https://confluence.atlassian.com/x/8YdKLg), including the list of events and the recipients who will receive notifications for those events.  **[Permissions](#permissions) required:** Permission to access Jira, however, the user must have permission to administer at least one project associated with the notification scheme.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **id** | **long** | The ID of the notification scheme. Use [Get notification schemes paginated](#api-rest-api-3-notificationscheme-get) to get a list of notification scheme IDs. |  |
| **expand** | **string** | Use [expand](#expansion) to include additional information in the response. This parameter accepts a comma-separated list. Expand options include:   *  &#x60;all&#x60; Returns all expandable information  *  &#x60;field&#x60; Returns information about any custom fields assigned to receive an event  *  &#x60;group&#x60; Returns information about any groups assigned to receive an event  *  &#x60;notificationSchemeEvents&#x60; Returns a list of event associations. This list is returned for all expandable information  *  &#x60;projectRole&#x60; Returns information about any project roles assigned to receive an event  *  &#x60;user&#x60; Returns information about any users assigned to receive an event | [optional]  |

### Return type

[**NotificationScheme**](NotificationScheme.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if the request is invalid. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **404** | Returned if the notification scheme is not found or the user does not have permission to view it. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getnotificationschemetoprojectmappings"></a>
# **GetNotificationSchemeToProjectMappings**
> PageBeanNotificationSchemeAndProjectMappingJsonBean GetNotificationSchemeToProjectMappings (string startAt = null, string maxResults = null, List<string> notificationSchemeId = null, List<string> projectId = null)

Get projects using notification schemes paginated

Returns a [paginated](#pagination) mapping of project that have notification scheme assigned. You can provide either one or multiple notification scheme IDs or project IDs to filter by. If you don't provide any, this will return a list of all mappings. Note that only company-managed (classic) projects are supported. This is because team-managed projects don't have a concept of a default notification scheme. The mappings are ordered by projectId.  **[Permissions](#permissions) required:** Permission to access Jira.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **startAt** | **string** | The index of the first item to return in a page of results (page offset). | [optional] [default to &quot;0&quot;] |
| **maxResults** | **string** | The maximum number of items to return per page. | [optional] [default to &quot;50&quot;] |
| **notificationSchemeId** | [**List&lt;string&gt;**](string.md) | The list of notifications scheme IDs to be filtered out | [optional]  |
| **projectId** | [**List&lt;string&gt;**](string.md) | The list of project IDs to be filtered out | [optional]  |

### Return type

[**PageBeanNotificationSchemeAndProjectMappingJsonBean**](PageBeanNotificationSchemeAndProjectMappingJsonBean.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if search criteria are invalid, strings vs numbers for projectId, notificationSchemeId, startAt and maxResult |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getnotificationschemes"></a>
# **GetNotificationSchemes**
> PageBeanNotificationScheme GetNotificationSchemes (string startAt = null, string maxResults = null, List<string> id = null, List<string> projectId = null, bool onlyDefault = null, string expand = null)

Get notification schemes paginated

Returns a [paginated](#pagination) list of [notification schemes](https://confluence.atlassian.com/x/8YdKLg) ordered by the display name.  *Note that you should allow for events without recipients to appear in responses.*  **[Permissions](#permissions) required:** Permission to access Jira, however, the user must have permission to administer at least one project associated with a notification scheme for it to be returned.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **startAt** | **string** | The index of the first item to return in a page of results (page offset). | [optional] [default to &quot;0&quot;] |
| **maxResults** | **string** | The maximum number of items to return per page. | [optional] [default to &quot;50&quot;] |
| **id** | [**List&lt;string&gt;**](string.md) | The list of notification schemes IDs to be filtered by | [optional]  |
| **projectId** | [**List&lt;string&gt;**](string.md) | The list of projects IDs to be filtered by | [optional]  |
| **onlyDefault** | **bool** | When set to true, returns only the default notification scheme. If you provide project IDs not associated with the default, returns an empty page. The default value is false. | [optional] [default to false] |
| **expand** | **string** | Use [expand](#expansion) to include additional information in the response. This parameter accepts a comma-separated list. Expand options include:   *  &#x60;all&#x60; Returns all expandable information  *  &#x60;field&#x60; Returns information about any custom fields assigned to receive an event  *  &#x60;group&#x60; Returns information about any groups assigned to receive an event  *  &#x60;notificationSchemeEvents&#x60; Returns a list of event associations. This list is returned for all expandable information  *  &#x60;projectRole&#x60; Returns information about any project roles assigned to receive an event  *  &#x60;user&#x60; Returns information about any users assigned to receive an event | [optional]  |

### Return type

[**PageBeanNotificationScheme**](PageBeanNotificationScheme.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. Only returns notification schemes that the user has permission to access. An empty list is returned if the user lacks permission to access all notification schemes. |  -  |
| **400** | Returned if the request isn&#39;t valid. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="removenotificationfromnotificationscheme"></a>
# **RemoveNotificationFromNotificationScheme**
> Object RemoveNotificationFromNotificationScheme (string notificationSchemeId, string notificationId)

Remove notification from notification scheme

Removes a notification from a notification scheme.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **notificationSchemeId** | **string** | The ID of the notification scheme. |  |
| **notificationId** | **string** | The ID of the notification. |  |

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
| **400** | Returned if the request isn&#39;t valid. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user doesn&#39;t have the necessary permission. |  -  |
| **404** | Returned if either the notification scheme or notification isn&#39;t found. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="updatenotificationscheme"></a>
# **UpdateNotificationScheme**
> Object UpdateNotificationScheme (string id, UpdateNotificationSchemeDetails updateNotificationSchemeDetails)

Update notification scheme

Updates a notification scheme.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **id** | **string** | The ID of the notification scheme. |  |
| **updateNotificationSchemeDetails** | [**UpdateNotificationSchemeDetails**](UpdateNotificationSchemeDetails.md) |  |  |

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
| **400** | Returned if the request isn&#39;t valid. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user doesn&#39;t have the necessary permission. |  -  |
| **404** | Returned if the notification scheme isn&#39;t found. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

