# Atlassian.Api.FieldSchemesApi

All URIs are relative to *https://your-domain.atlassian.net*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**AssociateProjectsToFieldAssociationSchemes**](FieldSchemesApi.md#associateprojectstofieldassociationschemes) | **PUT** /rest/api/3/config/fieldschemes/projects | Associate projects to field schemes |
| [**CloneFieldAssociationScheme**](FieldSchemesApi.md#clonefieldassociationscheme) | **POST** /rest/api/3/config/fieldschemes/{id}/clone | Clone field scheme |
| [**CreateFieldAssociationScheme**](FieldSchemesApi.md#createfieldassociationscheme) | **POST** /rest/api/3/config/fieldschemes | Create field scheme |
| [**DeleteFieldAssociationScheme**](FieldSchemesApi.md#deletefieldassociationscheme) | **DELETE** /rest/api/3/config/fieldschemes/{id} | Delete a field scheme |
| [**GetFieldAssociationSchemeById**](FieldSchemesApi.md#getfieldassociationschemebyid) | **GET** /rest/api/3/config/fieldschemes/{id} | Get field scheme |
| [**GetFieldAssociationSchemeItemParameters**](FieldSchemesApi.md#getfieldassociationschemeitemparameters) | **GET** /rest/api/3/config/fieldschemes/{id}/fields/{fieldId}/parameters | Get field parameters |
| [**GetFieldAssociationSchemes**](FieldSchemesApi.md#getfieldassociationschemes) | **GET** /rest/api/3/config/fieldschemes | Get field schemes |
| [**GetProjectsWithFieldSchemes**](FieldSchemesApi.md#getprojectswithfieldschemes) | **GET** /rest/api/3/config/fieldschemes/projects | Get projects with field schemes |
| [**RemoveFieldAssociationSchemeItemParameters**](FieldSchemesApi.md#removefieldassociationschemeitemparameters) | **DELETE** /rest/api/3/config/fieldschemes/fields/parameters | Remove field parameters |
| [**RemoveFieldsAssociatedWithSchemes**](FieldSchemesApi.md#removefieldsassociatedwithschemes) | **DELETE** /rest/api/3/config/fieldschemes/fields | Remove fields associated with field schemes |
| [**SearchFieldAssociationSchemeFields**](FieldSchemesApi.md#searchfieldassociationschemefields) | **GET** /rest/api/3/config/fieldschemes/{id}/fields | Search field scheme fields |
| [**SearchFieldAssociationSchemeProjects**](FieldSchemesApi.md#searchfieldassociationschemeprojects) | **GET** /rest/api/3/config/fieldschemes/{id}/projects | Search field scheme projects |
| [**UpdateFieldAssociationScheme**](FieldSchemesApi.md#updatefieldassociationscheme) | **PUT** /rest/api/3/config/fieldschemes/{id} | Update field scheme |
| [**UpdateFieldAssociationSchemeItemParameters**](FieldSchemesApi.md#updatefieldassociationschemeitemparameters) | **PUT** /rest/api/3/config/fieldschemes/fields/parameters | Update field parameters |
| [**UpdateFieldsAssociatedWithSchemes**](FieldSchemesApi.md#updatefieldsassociatedwithschemes) | **PUT** /rest/api/3/config/fieldschemes/fields | Update fields associated with field schemes |

<a id="associateprojectstofieldassociationschemes"></a>
# **AssociateProjectsToFieldAssociationSchemes**
> FieldSchemeToProjectsResponse AssociateProjectsToFieldAssociationSchemes (Dictionary<string, FieldSchemeToProjectsRequest> requestBody)

Associate projects to field schemes

Associate projects to field association schemes.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **requestBody** | [**Dictionary&lt;string, FieldSchemeToProjectsRequest&gt;**](FieldSchemeToProjectsRequest.md) |  |  |

### Return type

[**FieldSchemeToProjectsResponse**](FieldSchemeToProjectsResponse.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the association was successful. |  -  |
| **204** | The request completed successfully. No additional content will be sent in the response. |  -  |
| **207** | Returned if the association was partially successful. |  -  |
| **400** | Returned if the request is invalid. If request is malformed, returns a collection of errors. If request is well-formed but contains invalid scheme or project IDs, returns failure details. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have the required permissions |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="clonefieldassociationscheme"></a>
# **CloneFieldAssociationScheme**
> CreateFieldAssociationSchemeResponse CloneFieldAssociationScheme (long id, CreateFieldAssociationSchemeRequest createFieldAssociationSchemeRequest)

Clone field scheme

Endpoint for cloning an existing field association scheme into a new one.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **id** | **long** | The ID of the source field association scheme to clone from |  |
| **createFieldAssociationSchemeRequest** | [**CreateFieldAssociationSchemeRequest**](CreateFieldAssociationSchemeRequest.md) | The request containing the name and description for the new scheme |  |

### Return type

[**CreateFieldAssociationSchemeResponse**](CreateFieldAssociationSchemeResponse.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the clone was successful. |  -  |
| **400** | Returned if the request is invalid. If request is malformed, returns a collection of errors. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have the required permissions |  -  |
| **404** | Returned if the feature flag is disabled or the source scheme ID is not found. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="createfieldassociationscheme"></a>
# **CreateFieldAssociationScheme**
> CreateFieldAssociationSchemeResponse CreateFieldAssociationScheme (CreateFieldAssociationSchemeRequest createFieldAssociationSchemeRequest)

Create field scheme

Endpoint for creating a new field association scheme.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **createFieldAssociationSchemeRequest** | [**CreateFieldAssociationSchemeRequest**](CreateFieldAssociationSchemeRequest.md) | The request containing the name and description of the field association scheme |  |

### Return type

[**CreateFieldAssociationSchemeResponse**](CreateFieldAssociationSchemeResponse.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the creation was successful. |  -  |
| **400** | Returned if the request is invalid. If request is malformed, returns a collection of errors. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have the required permissions |  -  |
| **404** | Returned if the feature flag is disabled or the scheme ID is not found. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="deletefieldassociationscheme"></a>
# **DeleteFieldAssociationScheme**
> DeleteFieldAssociationSchemeResponse DeleteFieldAssociationScheme (long id)

Delete a field scheme

Delete a specified field association scheme  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **id** | **long** | The ID of the field association scheme to delete. |  |

### Return type

[**DeleteFieldAssociationSchemeResponse**](DeleteFieldAssociationSchemeResponse.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the field association scheme deletion was successful. |  -  |
| **400** | Returned if the scheme that the user is attempting to delete is a system scheme. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have the required permissions |  -  |
| **404** | Return if the provided ID does not match any existing field association scheme |  -  |
| **409** | Return if the scheme that the user is attempting to delete is still in use. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getfieldassociationschemebyid"></a>
# **GetFieldAssociationSchemeById**
> GetFieldAssociationSchemeByIdResponse GetFieldAssociationSchemeById (long id)

Get field scheme

Endpoint for fetching a field association scheme by its ID  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **id** | **long** | The scheme id to fetch |  |

### Return type

[**GetFieldAssociationSchemeByIdResponse**](GetFieldAssociationSchemeByIdResponse.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if a field association scheme matches the given scheme ID |  -  |
| **403** | Returned if the user does not have the required permissions |  -  |
| **404** | Returned if provided ID does not match any field association schemes |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getfieldassociationschemeitemparameters"></a>
# **GetFieldAssociationSchemeItemParameters**
> GetFieldAssociationParametersResponse GetFieldAssociationSchemeItemParameters (long id, string fieldId)

Get field parameters

Retrieve field association parameters on a field association scheme  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **id** | **long** | the ID of the field association scheme to retrieve parameters for |  |
| **fieldId** | **string** | the ID of the field |  |

### Return type

[**GetFieldAssociationParametersResponse**](GetFieldAssociationParametersResponse.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the parameters fetched were successful. |  -  |
| **400** | Returned if the request is invalid. If request is malformed, returns a collection of errors. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have the required permissions |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getfieldassociationschemes"></a>
# **GetFieldAssociationSchemes**
> PageBean2GetFieldAssociationSchemeResponse GetFieldAssociationSchemes (List<long> projectId = null, string query = null, long startAt = null, int maxResults = null)

Get field schemes

REST endpoint for retrieving a paginated list of field association schemes with optional filtering.  This endpoint allows clients to fetch field association schemes with optional filtering by project IDs and text queries. The response includes scheme details with navigation links and filter metadata when applicable.  Filtering Behavior:   *  When projectId or query parameters are provided, the response includes matchedFilters metadata showing which filters were applied.  *  When no filters are applied, matchedFilters is omitted from individual scheme objects  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **projectId** | [**List&lt;long&gt;**](long.md) | (optional) List of project IDs to filter schemes by. If not provided, schemes from all projects are returned. | [optional]  |
| **query** | **string** | (optional) Text filter for scheme name or description matching (case-insensitive). If not provided, no text filtering is applied. | [optional]  |
| **startAt** | **long** | Zero-based index of the first item to return (default: 0) | [optional] [default to 0] |
| **maxResults** | **int** | Maximum number of items to return per page (default: 50, max: 100) | [optional] [default to 50] |

### Return type

[**PageBean2GetFieldAssociationSchemeResponse**](PageBean2GetFieldAssociationSchemeResponse.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Pagianted list of field association schemes |  -  |
| **400** | Returned if the request parameters are invalid (e.g., negative startAt, maxResults exceeding limit). |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have the required permissions. |  -  |
| **404** | Returned if the feature flag is disabled. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getprojectswithfieldschemes"></a>
# **GetProjectsWithFieldSchemes**
> PageBean2GetProjectsWithFieldSchemesResponse GetProjectsWithFieldSchemes (List<long> projectId, long startAt = null, int maxResults = null)

Get projects with field schemes

Get projects with field association schemes. This will be a temporary API but useful when transitioning from the legacy field configuration APIs to the new ones.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **projectId** | [**List&lt;long&gt;**](long.md) | List of project ids to filter the results by. |  |
| **startAt** | **long** | The starting index of the returned projects. Base index: 0. | [optional] [default to 0] |
| **maxResults** | **int** | The maximum number of projects to return per page, maximum allowed value is 100. | [optional] [default to 50] |

### Return type

[**PageBean2GetProjectsWithFieldSchemesResponse**](PageBean2GetProjectsWithFieldSchemesResponse.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returns the list of project with field association schemes. |  -  |
| **400** | Returned if the request is invalid. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have the required permissions. |  -  |
| **404** | Returned if the feature flag is disabled. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="removefieldassociationschemeitemparameters"></a>
# **RemoveFieldAssociationSchemeItemParameters**
> void RemoveFieldAssociationSchemeItemParameters (Dictionary<string, List<ParameterRemovalDetails>> requestBody)

Remove field parameters

Remove field association parameters overrides for work types.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **requestBody** | [**Dictionary&lt;string, List&lt;ParameterRemovalDetails&gt;&gt;**](List.md) |  |  |

### Return type

void (empty response body)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the removal was successful. |  -  |
| **204** | The request completed successfully. No additional content will be sent in the response. |  -  |
| **207** | Returned if the removal was partially successful. |  -  |
| **400** | Returned if the request is invalid. If request is malformed, returns a collection of errors. If request is well-formed but contains invalid scheme or project IDs, returns failure details. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have the required permissions |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="removefieldsassociatedwithschemes"></a>
# **RemoveFieldsAssociatedWithSchemes**
> MinimalFieldSchemeToFieldsResponse RemoveFieldsAssociatedWithSchemes (Dictionary<string, RemoveFieldAssociationsRequestItem> requestBody)

Remove fields associated with field schemes

Remove fields associated with field association schemes.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **requestBody** | [**Dictionary&lt;string, RemoveFieldAssociationsRequestItem&gt;**](RemoveFieldAssociationsRequestItem.md) | The request containing the schemes and fields to be removed. |  |

### Return type

[**MinimalFieldSchemeToFieldsResponse**](MinimalFieldSchemeToFieldsResponse.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the field association update was successful. |  -  |
| **204** | The request completed successfully. No additional content will be sent in the response. |  -  |
| **207** | Returned if the field association update was partially successful. |  -  |
| **400** | Returned if the request is invalid. If request is malformed, returns a collection of errors. If request is well-formed but contains invalid scheme or field IDs, returns failure details. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have the required permissions |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="searchfieldassociationschemefields"></a>
# **SearchFieldAssociationSchemeFields**
> PageBean2FieldAssociationSchemeFieldSearchResult SearchFieldAssociationSchemeFields (long id, long startAt = null, int maxResults = null, List<string> fieldId = null)

Search field scheme fields

Search for fields belonging to a given field association scheme.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **id** | **long** | The scheme ID to search for child fields |  |
| **startAt** | **long** | The starting index of the returned fields. Base index: 0. | [optional] [default to 0] |
| **maxResults** | **int** | The maximum number of fields to return per page, maximum allowed value is 100. | [optional] [default to 50] |
| **fieldId** | [**List&lt;string&gt;**](string.md) | The field IDs to filter by, if empty then all fields belonging to a field association scheme will be returned | [optional]  |

### Return type

[**PageBean2FieldAssociationSchemeFieldSearchResult**](PageBean2FieldAssociationSchemeFieldSearchResult.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returns the matching fields, at the specified page of the results. |  -  |
| **400** | Returned if the request parameters are invalid (e.g., negative startAt, maxResults exceeding limit, duplicate fieldIds). |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have the required permissions. |  -  |
| **404** | Returned if the feature flag is disabled or the scheme ID is not found. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="searchfieldassociationschemeprojects"></a>
# **SearchFieldAssociationSchemeProjects**
> PageBean2FieldAssociationSchemeProjectSearchResult SearchFieldAssociationSchemeProjects (long id, long startAt = null, int maxResults = null, List<long> projectId = null)

Search field scheme projects

REST Endpoint for searching for projects belonging to a given field association scheme  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **id** | **long** | The scheme id to search for associated projects |  |
| **startAt** | **long** | The starting index of the returned projects. Base index: 0. | [optional] [default to 0] |
| **maxResults** | **int** | The maximum number of projects to return per page, maximum allowed value is 100. | [optional] [default to 50] |
| **projectId** | [**List&lt;long&gt;**](long.md) | The project Ids to filter by, if empty then all projects belonging to a field association scheme will be returned | [optional]  |

### Return type

[**PageBean2FieldAssociationSchemeProjectSearchResult**](PageBean2FieldAssociationSchemeProjectSearchResult.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returns a paginated list of projects associated with the field association scheme, matching the specified filter criteria. |  -  |
| **400** | 400 response |  -  |
| **401** | 401 response |  -  |
| **403** | 403 response |  -  |
| **404** | 404 response |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="updatefieldassociationscheme"></a>
# **UpdateFieldAssociationScheme**
> UpdateFieldAssociationSchemeResponse UpdateFieldAssociationScheme (long id, UpdateFieldAssociationSchemeRequest updateFieldAssociationSchemeRequest)

Update field scheme

Endpoint for updating an existing field association scheme.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **id** | **long** |  |  |
| **updateFieldAssociationSchemeRequest** | [**UpdateFieldAssociationSchemeRequest**](UpdateFieldAssociationSchemeRequest.md) | The request containing the desired updates to the field association scheme |  |

### Return type

[**UpdateFieldAssociationSchemeResponse**](UpdateFieldAssociationSchemeResponse.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the update was successful. |  -  |
| **400** | Returned if the request is invalid. If request is malformed, returns a collection of errors. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have the required permissions |  -  |
| **404** | Returned if the feature flag is disabled or the scheme ID is not found. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="updatefieldassociationschemeitemparameters"></a>
# **UpdateFieldAssociationSchemeItemParameters**
> UpdateFieldSchemeParametersResponse UpdateFieldAssociationSchemeItemParameters (Dictionary<string, List<UpdateFieldSchemeParametersRequest>> requestBody)

Update field parameters

Update field association item parameters in field association schemes.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **requestBody** | [**Dictionary&lt;string, List&lt;UpdateFieldSchemeParametersRequest&gt;&gt;**](List.md) | The request containing the field association scheme id and the parameters to update. |  |

### Return type

[**UpdateFieldSchemeParametersResponse**](UpdateFieldSchemeParametersResponse.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the field parameter update was successful. |  -  |
| **204** | The request completed successfully. No additional content will be sent in the response. |  -  |
| **207** | Returned if the field parameter update was partially successful. |  -  |
| **400** | Returned if the request is invalid. If request is malformed, returns a collection of errors. If request is well-formed but contains invalid scheme or field IDs, returns failure details. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have the required permissions |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="updatefieldsassociatedwithschemes"></a>
# **UpdateFieldsAssociatedWithSchemes**
> FieldSchemeToFieldsResponse UpdateFieldsAssociatedWithSchemes (Dictionary<string, List<UpdateFieldAssociationsRequestItem>> requestBody)

Update fields associated with field schemes

Update fields associated with field association schemes.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **requestBody** | [**Dictionary&lt;string, List&lt;UpdateFieldAssociationsRequestItem&gt;&gt;**](List.md) | The request containing the schemes and work types to associate each field with. |  |

### Return type

[**FieldSchemeToFieldsResponse**](FieldSchemeToFieldsResponse.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the field association update was successful. |  -  |
| **204** | The request completed successfully. No additional content will be sent in the response. |  -  |
| **207** | Returned if the field association update was partially successful. |  -  |
| **400** | Returned if the request is invalid. If request is malformed, returns a collection of errors. If request is well-formed but contains invalid scheme or field IDs, returns failure details. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have the required permissions |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

