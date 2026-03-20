# Atlassian.Api.DynamicModulesApi

All URIs are relative to *https://your-domain.atlassian.net*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**DynamicModulesResourceGetModulesGet**](DynamicModulesApi.md#dynamicmodulesresourcegetmodulesget) | **GET** /rest/atlassian-connect/1/app/module/dynamic | Get modules |
| [**DynamicModulesResourceRegisterModulesPost**](DynamicModulesApi.md#dynamicmodulesresourceregistermodulespost) | **POST** /rest/atlassian-connect/1/app/module/dynamic | Register modules |
| [**DynamicModulesResourceRemoveModulesDelete**](DynamicModulesApi.md#dynamicmodulesresourceremovemodulesdelete) | **DELETE** /rest/atlassian-connect/1/app/module/dynamic | Remove modules |

<a id="dynamicmodulesresourcegetmodulesget"></a>
# **DynamicModulesResourceGetModulesGet**
> ConnectModules DynamicModulesResourceGetModulesGet ()

Get modules

Returns all modules registered dynamically by the calling app.  **[Permissions](#permissions) required:** Only Connect apps can make this request.


### Parameters
This endpoint does not need any parameter.
### Return type

[**ConnectModules**](ConnectModules.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **401** | Returned if the call is not from a Connect app. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="dynamicmodulesresourceregistermodulespost"></a>
# **DynamicModulesResourceRegisterModulesPost**
> void DynamicModulesResourceRegisterModulesPost (ConnectModules connectModules)

Register modules

Registers a list of modules.  **[Permissions](#permissions) required:** Only Connect apps can make this request.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **connectModules** | [**ConnectModules**](ConnectModules.md) |  |  |

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if: * any of the provided modules is invalid. For example, required properties are missing. * any of the modules conflict with registered dynamic modules or modules defined in the app descriptor. For example, there are duplicate keys.  Details of the issues encountered are included in the error message. |  -  |
| **401** | Returned if the call is not from a Connect app. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="dynamicmodulesresourceremovemodulesdelete"></a>
# **DynamicModulesResourceRemoveModulesDelete**
> void DynamicModulesResourceRemoveModulesDelete (List<string> moduleKey = null)

Remove modules

Remove all or a list of modules registered by the calling app.  **[Permissions](#permissions) required:** Only Connect apps can make this request.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **moduleKey** | [**List&lt;string&gt;**](string.md) | The key of the module to remove. To include multiple module keys, provide multiple copies of this parameter. For example, &#x60;moduleKey&#x3D;dynamic-attachment-entity-property&amp;moduleKey&#x3D;dynamic-select-field&#x60;. Nonexistent keys are ignored. | [optional]  |

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Returned if the request is successful. |  -  |
| **401** | Returned if the call is not from a Connect app. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

