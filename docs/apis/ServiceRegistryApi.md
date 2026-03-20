# Atlassian.Api.ServiceRegistryApi

All URIs are relative to *https://your-domain.atlassian.net*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**ServiceRegistryResourceServicesGet**](ServiceRegistryApi.md#serviceregistryresourceservicesget) | **GET** /rest/atlassian-connect/1/service-registry | Retrieve the attributes of service registries |

<a id="serviceregistryresourceservicesget"></a>
# **ServiceRegistryResourceServicesGet**
> List&lt;ServiceRegistry&gt; ServiceRegistryResourceServicesGet (List<string> serviceIds)

Retrieve the attributes of service registries

Retrieve the attributes of given service registries.  **[Permissions](#permissions) required:** Only Connect apps can make this request and the servicesIds belong to the tenant you are requesting


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **serviceIds** | [**List&lt;string&gt;**](string.md) | The ID of the services (the strings starting with \&quot;b:\&quot; need to be decoded in Base64). |  |

### Return type

[**List&lt;ServiceRegistry&gt;**](ServiceRegistry.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if the request is invalid. |  -  |
| **401** | The request needs to be authenticated. |  -  |
| **403** | The request isn&#39;t authorized. |  -  |
| **500** | The endpoint failed internally. |  -  |
| **501** | The endpoint isn&#39;t ready for receiving requests. |  -  |
| **504** | The upstream service is busy. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

