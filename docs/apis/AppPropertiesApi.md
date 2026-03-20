# Atlassian.Api.AppPropertiesApi

All URIs are relative to *https://your-domain.atlassian.net*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**AddonPropertiesResourceDeleteAddonPropertyDelete**](AppPropertiesApi.md#addonpropertiesresourcedeleteaddonpropertydelete) | **DELETE** /rest/atlassian-connect/1/addons/{addonKey}/properties/{propertyKey} | Delete app property |
| [**AddonPropertiesResourceGetAddonPropertiesGet**](AppPropertiesApi.md#addonpropertiesresourcegetaddonpropertiesget) | **GET** /rest/atlassian-connect/1/addons/{addonKey}/properties | Get app properties |
| [**AddonPropertiesResourceGetAddonPropertyGet**](AppPropertiesApi.md#addonpropertiesresourcegetaddonpropertyget) | **GET** /rest/atlassian-connect/1/addons/{addonKey}/properties/{propertyKey} | Get app property |
| [**AddonPropertiesResourcePutAddonPropertyPut**](AppPropertiesApi.md#addonpropertiesresourceputaddonpropertyput) | **PUT** /rest/atlassian-connect/1/addons/{addonKey}/properties/{propertyKey} | Set app property |
| [**DeleteForgeAppProperty**](AppPropertiesApi.md#deleteforgeappproperty) | **DELETE** /rest/forge/1/app/properties/{propertyKey} | Delete app property (Forge) |
| [**GetForgeAppProperty**](AppPropertiesApi.md#getforgeappproperty) | **GET** /rest/forge/1/app/properties/{propertyKey} | Get app property (Forge) |
| [**GetForgeAppPropertyKeys**](AppPropertiesApi.md#getforgeapppropertykeys) | **GET** /rest/forge/1/app/properties | Get app property keys (Forge) |
| [**PutForgeAppProperty**](AppPropertiesApi.md#putforgeappproperty) | **PUT** /rest/forge/1/app/properties/{propertyKey} | Set app property (Forge) |

<a id="addonpropertiesresourcedeleteaddonpropertydelete"></a>
# **AddonPropertiesResourceDeleteAddonPropertyDelete**
> void AddonPropertiesResourceDeleteAddonPropertyDelete (string addonKey, string propertyKey)

Delete app property

Deletes an app's property.  **[Permissions](#permissions) required:** Only a Connect app whose key matches `addonKey` can make this request. Additionally, Forge apps can access Connect app properties (stored against the same `app.connect.key`).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **addonKey** | **string** | The key of the app, as defined in its descriptor. |  |
| **propertyKey** | **string** | The key of the property. |  |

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
| **204** | Returned if the request is successful. |  -  |
| **400** | Returned if the property key is longer than 127 characters. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **404** | Returned if the property is not found or doesn&#39;t belong to the app. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="addonpropertiesresourcegetaddonpropertiesget"></a>
# **AddonPropertiesResourceGetAddonPropertiesGet**
> PropertyKeys AddonPropertiesResourceGetAddonPropertiesGet (string addonKey)

Get app properties

Gets all the properties of an app.  **[Permissions](#permissions) required:** Only a Connect app whose key matches `addonKey` can make this request. Additionally, Forge apps can access Connect app properties (stored against the same `app.connect.key`).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **addonKey** | **string** | The key of the app, as defined in its descriptor. |  |

### Return type

[**PropertyKeys**](PropertyKeys.md)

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

<a id="addonpropertiesresourcegetaddonpropertyget"></a>
# **AddonPropertiesResourceGetAddonPropertyGet**
> EntityProperty AddonPropertiesResourceGetAddonPropertyGet (string addonKey, string propertyKey)

Get app property

Returns the key and value of an app's property.  **[Permissions](#permissions) required:** Only a Connect app whose key matches `addonKey` can make this request. Additionally, Forge apps can access Connect app properties (stored against the same `app.connect.key`).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **addonKey** | **string** | The key of the app, as defined in its descriptor. |  |
| **propertyKey** | **string** | The key of the property. |  |

### Return type

[**EntityProperty**](EntityProperty.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if the property key is longer than 127 characters. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **404** | Returned if the property is not found or doesn&#39;t belong to the app. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="addonpropertiesresourceputaddonpropertyput"></a>
# **AddonPropertiesResourcePutAddonPropertyPut**
> OperationMessage AddonPropertiesResourcePutAddonPropertyPut (string addonKey, string propertyKey, Object body)

Set app property

Sets the value of an app's property. Use this resource to store custom data for your app.  The value of the request body must be a [valid](http://tools.ietf.org/html/rfc4627), non-empty JSON blob. The maximum length is 32768 characters.  **[Permissions](#permissions) required:** Only a Connect app whose key matches `addonKey` can make this request. Additionally, Forge apps can access Connect app properties (stored against the same `app.connect.key`).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **addonKey** | **string** | The key of the app, as defined in its descriptor. |  |
| **propertyKey** | **string** | The key of the property. |  |
| **body** | **Object** |  |  |

### Return type

[**OperationMessage**](OperationMessage.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the property is updated. |  -  |
| **201** | Returned is the property is created. |  -  |
| **400** | Returned if:   * the property key is longer than 127 characters.   * the value is not valid JSON.   * the value is longer than 32768 characters. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="deleteforgeappproperty"></a>
# **DeleteForgeAppProperty**
> void DeleteForgeAppProperty (string propertyKey)

Delete app property (Forge)

Deletes a Forge app's property.  **[Permissions](#permissions) required:** Only Forge apps can make this request. This API can only be accessed using **[asApp()](https://developer.atlassian.com/platform/forge/apis-reference/fetch-api-product.requestjira/#method-signature)** requests from Forge.  The new `write:app-data:jira` OAuth scope is 100% optional now, and not using it won't break your app. However, we recommend adding it to your app's scope list because we will eventually make it mandatory.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **propertyKey** | **string** | The key of the property. |  |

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
| **204** | Returned if the request is successful. |  -  |
| **400** | Returned if the property key is longer than 127 characters. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the request isn&#39;t made directly by an app or if it&#39;s an impersonated request. |  -  |
| **404** | Returned if the property isn&#39;t found or doesn&#39;t belong to the app. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getforgeappproperty"></a>
# **GetForgeAppProperty**
> GetForgeAppProperty200Response GetForgeAppProperty (string propertyKey)

Get app property (Forge)

Returns the value of a Forge app's property.  **[Permissions](#permissions) required:** Only Forge apps can make this request. This API can only be accessed using **[asApp()](https://developer.atlassian.com/platform/forge/apis-reference/fetch-api-product.requestjira/#method-signature)** requests from Forge.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **propertyKey** | **string** | The key of the property. |  |

### Return type

[**GetForgeAppProperty200Response**](GetForgeAppProperty200Response.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if the property key is longer than 127 characters. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the request isn&#39;t made directly by an app or if it&#39;s an impersonated request. |  -  |
| **404** | Returned if the property isn&#39;t found or doesn&#39;t belong to the app. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getforgeapppropertykeys"></a>
# **GetForgeAppPropertyKeys**
> GetForgeAppPropertyKeys200Response GetForgeAppPropertyKeys ()

Get app property keys (Forge)

Returns all property keys for the Forge app.  **[Permissions](#permissions) required:** Only Forge apps can make this request. This API can only be accessed using **[asApp()](https://developer.atlassian.com/platform/forge/apis-reference/fetch-api-product.requestjira/#method-signature)** requests from Forge.


### Parameters
This endpoint does not need any parameter.
### Return type

[**GetForgeAppPropertyKeys200Response**](GetForgeAppPropertyKeys200Response.md)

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
| **403** | Returned if the request isn&#39;t made directly by an app or if it&#39;s an impersonated request. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="putforgeappproperty"></a>
# **PutForgeAppProperty**
> OperationMessage PutForgeAppProperty (string propertyKey, Object body)

Set app property (Forge)

Sets the value of a Forge app's property. These values can be retrieved in [Jira expressions](/cloud/jira/platform/jira-expressions/) through the `app` [context variable](/cloud/jira/platform/jira-expressions/#context-variables). They are also available in [entity property display conditions](/platform/forge/manifest-reference/display-conditions/entity-property-conditions/).  For other use cases, use the [Storage API](/platform/forge/runtime-reference/storage-api/).  The value of the request body must be a [valid](http://tools.ietf.org/html/rfc4627), non-empty JSON blob. The maximum length is 32768 characters.  **[Permissions](#permissions) required:** Only Forge apps can make this request. This API can only be accessed using **[asApp()](https://developer.atlassian.com/platform/forge/apis-reference/fetch-api-product.requestjira/#method-signature)** requests from Forge.  The new `write:app-data:jira` OAuth scope is 100% optional now, and not using it won't break your app. However, we recommend adding it to your app's scope list because we will eventually make it mandatory.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **propertyKey** | **string** | The key of the property. |  |
| **body** | **Object** |  |  |

### Return type

[**OperationMessage**](OperationMessage.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the property is updated. |  -  |
| **201** | Returned is the property is created. |  -  |
| **400** | Returned if:   * the property key is longer than 127 characters.   * the value isn&#39;t valid JSON.   * the value is longer than 32768 characters. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the request isn&#39;t made directly by an app or if it&#39;s an impersonated request. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

