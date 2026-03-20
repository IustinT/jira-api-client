# Atlassian.Api.ProjectFeaturesApi

All URIs are relative to *https://your-domain.atlassian.net*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**GetFeaturesForProject**](ProjectFeaturesApi.md#getfeaturesforproject) | **GET** /rest/api/3/project/{projectIdOrKey}/features | Get project features |
| [**ToggleFeatureForProject**](ProjectFeaturesApi.md#togglefeatureforproject) | **PUT** /rest/api/3/project/{projectIdOrKey}/features/{featureKey} | Set project feature state |

<a id="getfeaturesforproject"></a>
# **GetFeaturesForProject**
> ContainerForProjectFeatures GetFeaturesForProject (string projectIdOrKey)

Get project features

Returns the list of features for a project.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **projectIdOrKey** | **string** | The ID or (case-sensitive) key of the project. |  |

### Return type

[**ContainerForProjectFeatures**](ContainerForProjectFeatures.md)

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
| **403** | Returned if the user does not have the required permissions. |  -  |
| **404** | Returned if the project is not found. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="togglefeatureforproject"></a>
# **ToggleFeatureForProject**
> ContainerForProjectFeatures ToggleFeatureForProject (string projectIdOrKey, string featureKey, ProjectFeatureState projectFeatureState)

Set project feature state

Sets the state of a project feature.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **projectIdOrKey** | **string** | The ID or (case-sensitive) key of the project. |  |
| **featureKey** | **string** | The key of the feature. |  |
| **projectFeatureState** | [**ProjectFeatureState**](ProjectFeatureState.md) | Details of the feature state change. |  |

### Return type

[**ContainerForProjectFeatures**](ContainerForProjectFeatures.md)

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
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have the required permissions. |  -  |
| **404** | Returned if the project or project feature is not found. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

