# Atlassian.Api.LabelsApi

All URIs are relative to *https://your-domain.atlassian.net*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**GetAllLabels**](LabelsApi.md#getalllabels) | **GET** /rest/api/3/label | Get all labels |

<a id="getalllabels"></a>
# **GetAllLabels**
> PageBeanString GetAllLabels (long startAt = null, int maxResults = null)

Get all labels

Returns a [paginated](#pagination) list of labels.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **startAt** | **long** | The index of the first item to return in a page of results (page offset). | [optional] [default to 0] |
| **maxResults** | **int** | The maximum number of items to return per page. | [optional] [default to 1000] |

### Return type

[**PageBeanString**](PageBeanString.md)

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

