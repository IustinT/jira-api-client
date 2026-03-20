# Atlassian.Api.PrioritySchemesApi

All URIs are relative to *https://your-domain.atlassian.net*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**CreatePriorityScheme**](PrioritySchemesApi.md#createpriorityscheme) | **POST** /rest/api/3/priorityscheme | Create priority scheme |
| [**DeletePriorityScheme**](PrioritySchemesApi.md#deletepriorityscheme) | **DELETE** /rest/api/3/priorityscheme/{schemeId} | Delete priority scheme |
| [**GetAvailablePrioritiesByPriorityScheme**](PrioritySchemesApi.md#getavailableprioritiesbypriorityscheme) | **GET** /rest/api/3/priorityscheme/priorities/available | Get available priorities by priority scheme |
| [**GetPrioritiesByPriorityScheme**](PrioritySchemesApi.md#getprioritiesbypriorityscheme) | **GET** /rest/api/3/priorityscheme/{schemeId}/priorities | Get priorities by priority scheme |
| [**GetPrioritySchemes**](PrioritySchemesApi.md#getpriorityschemes) | **GET** /rest/api/3/priorityscheme | Get priority schemes |
| [**GetProjectsByPriorityScheme**](PrioritySchemesApi.md#getprojectsbypriorityscheme) | **GET** /rest/api/3/priorityscheme/{schemeId}/projects | Get projects by priority scheme |
| [**SuggestedPrioritiesForMappings**](PrioritySchemesApi.md#suggestedprioritiesformappings) | **POST** /rest/api/3/priorityscheme/mappings | Suggested priorities for mappings |
| [**UpdatePriorityScheme**](PrioritySchemesApi.md#updatepriorityscheme) | **PUT** /rest/api/3/priorityscheme/{schemeId} | Update priority scheme |

<a id="createpriorityscheme"></a>
# **CreatePriorityScheme**
> PrioritySchemeId CreatePriorityScheme (CreatePrioritySchemeDetails createPrioritySchemeDetails)

Create priority scheme

Creates a new priority scheme.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **createPrioritySchemeDetails** | [**CreatePrioritySchemeDetails**](CreatePrioritySchemeDetails.md) |  |  |

### Return type

[**PrioritySchemeId**](PrioritySchemeId.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Returned if the request is completed. |  -  |
| **202** | Returned if the request is accepted. |  -  |
| **400** | Returned if the request isn&#39;t valid.  **Mappings Validation Errors**   *  &#x60;&#x60;The priorities with IDs [ID 1, ID 2, ...] require mapping. Please provide mappings in the &#39;in&#39; mappings object, where these priorities are the keys with corresponding values.&#x60;&#x60; The listed priority ID(s) have not been provided as keys for &#x60;&#x60;in&#x60;&#x60; mappings but are required, add them to the mappings object. |  -  |
| **401** | Returned if the authentication credentials are incorrect. |  -  |
| **403** | Returned if the user doesn&#39;t have the necessary permissions. |  -  |
| **409** | Returned if an action with this priority scheme is still in progress. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="deletepriorityscheme"></a>
# **DeletePriorityScheme**
> Object DeletePriorityScheme (long schemeId)

Delete priority scheme

Deletes a priority scheme.  This operation is only available for priority schemes without any associated projects. Any associated projects must be removed from the priority scheme before this operation can be performed.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **schemeId** | **long** | The priority scheme ID. |  |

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
| **403** | Returned if the user doesn&#39;t have the necessary permissions. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getavailableprioritiesbypriorityscheme"></a>
# **GetAvailablePrioritiesByPriorityScheme**
> PageBeanPriorityWithSequence GetAvailablePrioritiesByPriorityScheme (string schemeId, string startAt = null, string maxResults = null, string query = null, List<string> exclude = null)

Get available priorities by priority scheme

Returns a [paginated](#pagination) list of priorities available for adding to a priority scheme.  **[Permissions](#permissions) required:** Permission to access Jira.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **schemeId** | **string** | The priority scheme ID. |  |
| **startAt** | **string** | The index of the first item to return in a page of results (page offset). | [optional] [default to &quot;0&quot;] |
| **maxResults** | **string** | The maximum number of items to return per page. | [optional] [default to &quot;50&quot;] |
| **query** | **string** | The string to query priorities on by name. | [optional] [default to &quot;&quot;] |
| **exclude** | [**List&lt;string&gt;**](string.md) | A list of priority IDs to exclude from the results. | [optional]  |

### Return type

[**PageBeanPriorityWithSequence**](PageBeanPriorityWithSequence.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if the request isn&#39;t valid. |  -  |
| **401** | Returned if the authentication credentials are incorrect. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getprioritiesbypriorityscheme"></a>
# **GetPrioritiesByPriorityScheme**
> PageBeanPriorityWithSequence GetPrioritiesByPriorityScheme (string schemeId, string startAt = null, string maxResults = null)

Get priorities by priority scheme

Returns a [paginated](#pagination) list of priorities by scheme.  **[Permissions](#permissions) required:** Permission to access Jira.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **schemeId** | **string** | The priority scheme ID. |  |
| **startAt** | **string** | The index of the first item to return in a page of results (page offset). | [optional] [default to &quot;0&quot;] |
| **maxResults** | **string** | The maximum number of items to return per page. | [optional] [default to &quot;50&quot;] |

### Return type

[**PageBeanPriorityWithSequence**](PageBeanPriorityWithSequence.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if the request isn&#39;t valid. |  -  |
| **401** | Returned if the authentication credentials are incorrect. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getpriorityschemes"></a>
# **GetPrioritySchemes**
> PageBeanPrioritySchemeWithPaginatedPrioritiesAndProjects GetPrioritySchemes (string startAt = null, string maxResults = null, List<long> priorityId = null, List<long> schemeId = null, string schemeName = null, bool onlyDefault = null, string orderBy = null, string expand = null)

Get priority schemes

Returns a [paginated](#pagination) list of priority schemes.  **[Permissions](#permissions) required:** Permission to access Jira.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **startAt** | **string** | The index of the first item to return in a page of results (page offset). | [optional] [default to &quot;0&quot;] |
| **maxResults** | **string** | The maximum number of items to return per page. | [optional] [default to &quot;50&quot;] |
| **priorityId** | [**List&lt;long&gt;**](long.md) | A set of priority IDs to filter by. To include multiple IDs, provide an ampersand-separated list. For example, &#x60;priorityId&#x3D;10000&amp;priorityId&#x3D;10001&#x60;. | [optional]  |
| **schemeId** | [**List&lt;long&gt;**](long.md) | A set of priority scheme IDs. To include multiple IDs, provide an ampersand-separated list. For example, &#x60;schemeId&#x3D;10000&amp;schemeId&#x3D;10001&#x60;. | [optional]  |
| **schemeName** | **string** | The name of scheme to search for. | [optional] [default to &quot;&quot;] |
| **onlyDefault** | **bool** | Whether only the default priority is returned. | [optional] [default to false] |
| **orderBy** | **string** | The ordering to return the priority schemes by. | [optional] [default to +name] |
| **expand** | **string** | A comma separated list of additional information to return. \&quot;priorities\&quot; will return priorities associated with the priority scheme. \&quot;projects\&quot; will return projects associated with the priority scheme. &#x60;expand&#x3D;priorities,projects&#x60;. | [optional]  |

### Return type

[**PageBeanPrioritySchemeWithPaginatedPrioritiesAndProjects**](PageBeanPrioritySchemeWithPaginatedPrioritiesAndProjects.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if the request isn&#39;t valid. |  -  |
| **401** | Returned if the authentication credentials are incorrect. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getprojectsbypriorityscheme"></a>
# **GetProjectsByPriorityScheme**
> PageBeanProject GetProjectsByPriorityScheme (string schemeId, string startAt = null, string maxResults = null, List<long> projectId = null, string query = null)

Get projects by priority scheme

Returns a [paginated](#pagination) list of projects by scheme.  **[Permissions](#permissions) required:** Permission to access Jira.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **schemeId** | **string** | The priority scheme ID. |  |
| **startAt** | **string** | The index of the first item to return in a page of results (page offset). | [optional] [default to &quot;0&quot;] |
| **maxResults** | **string** | The maximum number of items to return per page. | [optional] [default to &quot;50&quot;] |
| **projectId** | [**List&lt;long&gt;**](long.md) | The project IDs to filter by. For example, &#x60;projectId&#x3D;10000&amp;projectId&#x3D;10001&#x60;. | [optional]  |
| **query** | **string** | The string to query projects on by name. | [optional] [default to &quot;&quot;] |

### Return type

[**PageBeanProject**](PageBeanProject.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if the request isn&#39;t valid. |  -  |
| **401** | Returned if the authentication credentials are incorrect. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="suggestedprioritiesformappings"></a>
# **SuggestedPrioritiesForMappings**
> PageBeanPriorityWithSequence SuggestedPrioritiesForMappings (SuggestedMappingsRequestBean suggestedMappingsRequestBean)

Suggested priorities for mappings

Returns a [paginated](#pagination) list of priorities that would require mapping, given a change in priorities or projects associated with a priority scheme.  **[Permissions](#permissions) required:** Permission to access Jira.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **suggestedMappingsRequestBean** | [**SuggestedMappingsRequestBean**](SuggestedMappingsRequestBean.md) |  |  |

### Return type

[**PageBeanPriorityWithSequence**](PageBeanPriorityWithSequence.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if the request isn&#39;t valid. |  -  |
| **401** | Returned if the authentication credentials are incorrect. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="updatepriorityscheme"></a>
# **UpdatePriorityScheme**
> UpdatePrioritySchemeResponseBean UpdatePriorityScheme (long schemeId, UpdatePrioritySchemeRequestBean updatePrioritySchemeRequestBean)

Update priority scheme

Updates a priority scheme. This includes its details, the lists of priorities and projects in it  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **schemeId** | **long** | The ID of the priority scheme. |  |
| **updatePrioritySchemeRequestBean** | [**UpdatePrioritySchemeRequestBean**](UpdatePrioritySchemeRequestBean.md) |  |  |

### Return type

[**UpdatePrioritySchemeResponseBean**](UpdatePrioritySchemeResponseBean.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Returned if the request is accepted. |  -  |
| **400** | Returned if the request isn&#39;t valid.  **Mappings Validation Errors**   *  &#x60;&#x60;The changes to priority schemes require mapping of priorities. Please provide a value for the &#39;in&#39; mappings object.&#x60;&#x60; Priorities are being removed and/or projects are being added to the scheme, but &#x60;&#x60;in&#x60;&#x60; mappings are not provided.  *  &#x60;&#x60;The changes to priority schemes require mapping of priorities. Please provide a value for the &#39;out&#39; mappings object.&#x60;&#x60; Projects are being removed from the scheme, but &#x60;&#x60;out&#x60;&#x60; mappings are not provided.  *  &#x60;&#x60;The priorities with IDs [ID 1, ID 2, ...] provided as keys for the &#39;in&#39; mappings object do not exist. Please provide existing priority IDs.&#x60;&#x60; The listed priority ID(s) have been provided as keys for &#x60;&#x60;in&#x60;&#x60; mappings but do not exist. Please confirm the correct priority ID(s) have been provided, they should be priorities that exist on the Jira site which are used by projects being added to the current scheme, but are not in use by the current scheme.  *  &#x60;&#x60;The priorities with IDs [ID 1, ID 2, ...] provided as values for the &#39;in&#39; mappings object do not exist. Please provide existing priority IDs used by the current priority scheme.&#x60;&#x60; The listed priority ID(s) have been provided as values for &#x60;&#x60;in&#x60;&#x60; mappings but do not exist. Please confirm the correct priority ID(s) have been provided, they should be priorities that exist on the Jira site and are in use by the current scheme.  *  &#x60;&#x60;The priorities with IDs [ID 1, ID 2, ...] provided as keys for the &#39;out&#39; mappings object do not exist. Please provide existing priority IDs used by the current priority scheme.&#x60;&#x60; The listed priority ID(s) have been provided as keys for &#x60;&#x60;out&#x60;&#x60; mappings but are invalid. Please confirm the correct priority ID(s) have been provided, they should be priorities that exist on the Jira site and are in use by the current scheme.  *  &#x60;&#x60;The priorities with IDs [ID 1, ID 2, ...] provided as values for the &#39;out&#39; mappings object do not exist. Please provide existing priority IDs used by the default scheme.&#x60;&#x60; The listed priority ID(s) have been provided as values for &#x60;&#x60;out&#x60;&#x60; mappings but are invalid. Please confirm the correct priority ID(s) have been provided, they should be priorities that exist on the Jira site and are in use by the Default Priority Scheme, but are not in use by the current scheme.  *  &#x60;&#x60;The priorities with IDs [ID 1, ID 2, ...] do not require mapping. Please remove these keys and their corresponding values from the &#39;in&#39; mappings object.&#x60;&#x60; The listed priority ID(s) have been provided as keys for &#x60;&#x60;in&#x60;&#x60; mappings but are not required, they can be removed from the mappings object.  *  &#x60;&#x60;The priorities with IDs [ID 1, ID 2, ...] require mapping. Please provide mappings in the &#39;in&#39; mappings object, where these priorities are the keys with corresponding values.&#x60;&#x60; The listed priority ID(s) have not been provided as keys for &#x60;&#x60;in&#x60;&#x60; mappings but are required, add them to the mappings object.  *  &#x60;&#x60;The priorities with IDs [ID 1, ID 2, ...] being mapped to are not in the current scheme. Please remove these values and their corresponding keys from the &#39;in&#39; mappings object.&#x60;&#x60; The listed priority ID(s) have been provided as keys for &#x60;&#x60;in&#x60;&#x60; mappings but are not in use by the current scheme, they can be removed from the mappings object.  *  &#x60;&#x60;The priorities with IDs [ID 1, ID 2, ...] do not require mapping. Please remove these keys and their corresponding values from the &#39;out&#39; mappings object.&#x60;&#x60; The listed priority ID(s) hve been provided as keys for &#x60;&#x60;out&#x60;&#x60; mappings but are not required, they can be removed from the mappings object.  *  &#x60;&#x60;The priorities with IDs [ID 1, ID 2, ...] require mapping. Please provide mappings in the &#39;out&#39; mappings object, where these priorities are the keys with corresponding values.&#x60;&#x60; The listed priority ID(s) have not been provided as keys for &#x60;&#x60;out&#x60;&#x60; mappings but are required, add them to the mappings object.  *  &#x60;&#x60;The priorities with IDs [ID 1, ID 2, ...] being mapped to are not in the default scheme. Please remove these values and their corresponding keys from the &#39;out&#39; mappings object.&#x60;&#x60; The listed priority ID(s) have been provided as keys for &#x60;&#x60;out&#x60;&#x60; mappings but are not in use by the Default Priority Scheme, they can be removed from the mappings object. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user doesn&#39;t have the necessary permissions. |  -  |
| **409** | Returned if an action with this priority scheme is still in progress. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

