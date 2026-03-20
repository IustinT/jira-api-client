# Atlassian.Api.AppDataPoliciesApi

All URIs are relative to *https://your-domain.atlassian.net*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**GetPolicies**](AppDataPoliciesApi.md#getpolicies) | **GET** /rest/api/3/data-policy/project | Get data policy for projects |
| [**GetPolicy**](AppDataPoliciesApi.md#getpolicy) | **GET** /rest/api/3/data-policy | Get data policy for the workspace |

<a id="getpolicies"></a>
# **GetPolicies**
> ProjectDataPolicies GetPolicies (string ids = null)

Get data policy for projects

Returns data policies for the projects specified in the request.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **ids** | **string** | A list of project identifiers. This parameter accepts a comma-separated list. | [optional]  |

### Return type

[**ProjectDataPolicies**](ProjectDataPolicies.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if the request is not valid or includes invalid or not-permitted project identifiers. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the client is not authorized to make the request. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getpolicy"></a>
# **GetPolicy**
> WorkspaceDataPolicy GetPolicy ()

Get data policy for the workspace

Returns data policy for the workspace.


### Parameters
This endpoint does not need any parameter.
### Return type

[**WorkspaceDataPolicy**](WorkspaceDataPolicy.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the client is not authorized to make the request. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

