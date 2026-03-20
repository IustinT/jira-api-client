# Atlassian.Api.ClassificationLevelsApi

All URIs are relative to *https://your-domain.atlassian.net*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**GetAllUserDataClassificationLevels**](ClassificationLevelsApi.md#getalluserdataclassificationlevels) | **GET** /rest/api/3/classification-levels | Get all classification levels |

<a id="getalluserdataclassificationlevels"></a>
# **GetAllUserDataClassificationLevels**
> DataClassificationLevelsBean GetAllUserDataClassificationLevels (List<string> status = null, string orderBy = null)

Get all classification levels

Returns all classification levels.  **[Permissions](#permissions) required:** None.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **status** | [**List&lt;string&gt;**](string.md) | Optional set of statuses to filter by. | [optional]  |
| **orderBy** | **string** | Ordering of the results by a given field. If not provided, values will not be sorted. | [optional]  |

### Return type

[**DataClassificationLevelsBean**](DataClassificationLevelsBean.md)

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

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

