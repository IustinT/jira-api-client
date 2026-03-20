# Atlassian.Api.TimeTrackingApi

All URIs are relative to *https://your-domain.atlassian.net*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**GetAvailableTimeTrackingImplementations**](TimeTrackingApi.md#getavailabletimetrackingimplementations) | **GET** /rest/api/3/configuration/timetracking/list | Get all time tracking providers |
| [**GetSelectedTimeTrackingImplementation**](TimeTrackingApi.md#getselectedtimetrackingimplementation) | **GET** /rest/api/3/configuration/timetracking | Get selected time tracking provider |
| [**GetSharedTimeTrackingConfiguration**](TimeTrackingApi.md#getsharedtimetrackingconfiguration) | **GET** /rest/api/3/configuration/timetracking/options | Get time tracking settings |
| [**SelectTimeTrackingImplementation**](TimeTrackingApi.md#selecttimetrackingimplementation) | **PUT** /rest/api/3/configuration/timetracking | Select time tracking provider |
| [**SetSharedTimeTrackingConfiguration**](TimeTrackingApi.md#setsharedtimetrackingconfiguration) | **PUT** /rest/api/3/configuration/timetracking/options | Set time tracking settings |

<a id="getavailabletimetrackingimplementations"></a>
# **GetAvailableTimeTrackingImplementations**
> List&lt;TimeTrackingProvider&gt; GetAvailableTimeTrackingImplementations ()

Get all time tracking providers

Returns all time tracking providers. By default, Jira only has one time tracking provider: *JIRA provided time tracking*. However, you can install other time tracking providers via apps from the Atlassian Marketplace. For more information on time tracking providers, see the documentation for the [ Time Tracking Provider](https://developer.atlassian.com/cloud/jira/platform/modules/time-tracking-provider/) module.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters
This endpoint does not need any parameter.
### Return type

[**List&lt;TimeTrackingProvider&gt;**](TimeTrackingProvider.md)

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

<a id="getselectedtimetrackingimplementation"></a>
# **GetSelectedTimeTrackingImplementation**
> TimeTrackingProvider GetSelectedTimeTrackingImplementation ()

Get selected time tracking provider

Returns the time tracking provider that is currently selected. Note that if time tracking is disabled, then a successful but empty response is returned.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters
This endpoint does not need any parameter.
### Return type

[**TimeTrackingProvider**](TimeTrackingProvider.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful and time tracking is enabled. |  -  |
| **204** | Returned if the request is successful but time tracking is disabled. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have the necessary permission. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getsharedtimetrackingconfiguration"></a>
# **GetSharedTimeTrackingConfiguration**
> TimeTrackingConfiguration GetSharedTimeTrackingConfiguration ()

Get time tracking settings

Returns the time tracking settings. This includes settings such as the time format, default time unit, and others. For more information, see [Configuring time tracking](https://confluence.atlassian.com/x/qoXKM).  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters
This endpoint does not need any parameter.
### Return type

[**TimeTrackingConfiguration**](TimeTrackingConfiguration.md)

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

<a id="selecttimetrackingimplementation"></a>
# **SelectTimeTrackingImplementation**
> Object SelectTimeTrackingImplementation (TimeTrackingProvider timeTrackingProvider)

Select time tracking provider

Selects a time tracking provider.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **timeTrackingProvider** | [**TimeTrackingProvider**](TimeTrackingProvider.md) |  |  |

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
| **400** | Returned if the time tracking provider is not found. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have the necessary permission. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="setsharedtimetrackingconfiguration"></a>
# **SetSharedTimeTrackingConfiguration**
> TimeTrackingConfiguration SetSharedTimeTrackingConfiguration (TimeTrackingConfiguration timeTrackingConfiguration)

Set time tracking settings

Sets the time tracking settings.  **[Permissions](#permissions) required:** *Administer Jira* [global permission](https://confluence.atlassian.com/x/x4dKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **timeTrackingConfiguration** | [**TimeTrackingConfiguration**](TimeTrackingConfiguration.md) |  |  |

### Return type

[**TimeTrackingConfiguration**](TimeTrackingConfiguration.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if the request object is invalid. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have the necessary permission. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

