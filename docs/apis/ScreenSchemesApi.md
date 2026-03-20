# Atlassian.Api.ScreenSchemesApi

All URIs are relative to *https://your-domain.atlassian.net*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**CreateScreenScheme**](ScreenSchemesApi.md#createscreenscheme) | **POST** /rest/api/3/screenscheme | Create screen scheme |
| [**DeleteScreenScheme**](ScreenSchemesApi.md#deletescreenscheme) | **DELETE** /rest/api/3/screenscheme/{screenSchemeId} | Delete screen scheme |
| [**GetScreenSchemes**](ScreenSchemesApi.md#getscreenschemes) | **GET** /rest/api/3/screenscheme | Get screen schemes |
| [**UpdateScreenScheme**](ScreenSchemesApi.md#updatescreenscheme) | **PUT** /rest/api/3/screenscheme/{screenSchemeId} | Update screen scheme |

<a id="createscreenscheme"></a>
# **CreateScreenScheme**
> ScreenSchemeId CreateScreenScheme (ScreenSchemeDetails screenSchemeDetails)

Create screen scheme

Creates a screen scheme.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **screenSchemeDetails** | [**ScreenSchemeDetails**](ScreenSchemeDetails.md) |  |  |

### Return type

[**ScreenSchemeId**](ScreenSchemeId.md)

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
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have the required permissions. |  -  |
| **404** | Returned if a screen used as one of the screen types in the screen scheme is not found. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="deletescreenscheme"></a>
# **DeleteScreenScheme**
> void DeleteScreenScheme (string screenSchemeId)

Delete screen scheme

Deletes a screen scheme. A screen scheme cannot be deleted if it is used in an issue type screen scheme.  Only screens schemes used in classic projects can be deleted.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **screenSchemeId** | **string** | The ID of the screen scheme. |  |

### Return type

void (empty response body)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Returned if the screen scheme is deleted. |  -  |
| **400** | Returned if the screen scheme is used in an issue type screen scheme. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have the necessary permission. |  -  |
| **404** | Returned if the screen scheme is not found. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getscreenschemes"></a>
# **GetScreenSchemes**
> PageBeanScreenScheme GetScreenSchemes (long startAt = null, int maxResults = null, List<long> id = null, string expand = null, string queryString = null, string orderBy = null)

Get screen schemes

Returns a [paginated](#pagination) list of screen schemes.  Only screen schemes used in classic projects are returned.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **startAt** | **long** | The index of the first item to return in a page of results (page offset). | [optional] [default to 0] |
| **maxResults** | **int** | The maximum number of items to return per page. | [optional] [default to 25] |
| **id** | [**List&lt;long&gt;**](long.md) | The list of screen scheme IDs. To include multiple IDs, provide an ampersand-separated list. For example, &#x60;id&#x3D;10000&amp;id&#x3D;10001&#x60;. | [optional]  |
| **expand** | **string** | Use [expand](#expansion) include additional information in the response. This parameter accepts &#x60;issueTypeScreenSchemes&#x60; that, for each screen schemes, returns information about the issue type screen scheme the screen scheme is assigned to. | [optional] [default to &quot;&quot;] |
| **queryString** | **string** | String used to perform a case-insensitive partial match with screen scheme name. | [optional] [default to &quot;&quot;] |
| **orderBy** | **string** | [Order](#ordering) the results by a field:   *  &#x60;id&#x60; Sorts by screen scheme ID.  *  &#x60;name&#x60; Sorts by screen scheme name. | [optional]  |

### Return type

[**PageBeanScreenScheme**](PageBeanScreenScheme.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have the necessary permission. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="updatescreenscheme"></a>
# **UpdateScreenScheme**
> Object UpdateScreenScheme (string screenSchemeId, UpdateScreenSchemeDetails updateScreenSchemeDetails)

Update screen scheme

Updates a screen scheme. Only screen schemes used in classic projects can be updated.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **screenSchemeId** | **string** | The ID of the screen scheme. |  |
| **updateScreenSchemeDetails** | [**UpdateScreenSchemeDetails**](UpdateScreenSchemeDetails.md) | The screen scheme update details. |  |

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
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have the required permissions. |  -  |
| **404** | Returned if the screen scheme or a screen used as one of the screen types is not found. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

