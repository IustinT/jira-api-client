# Atlassian.Api.IssueCustomFieldValuesAppsApi

All URIs are relative to *https://your-domain.atlassian.net*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**UpdateCustomFieldValue**](IssueCustomFieldValuesAppsApi.md#updatecustomfieldvalue) | **PUT** /rest/api/3/app/field/{fieldIdOrKey}/value | Update custom field value |
| [**UpdateMultipleCustomFieldValues**](IssueCustomFieldValuesAppsApi.md#updatemultiplecustomfieldvalues) | **POST** /rest/api/3/app/field/value | Update custom fields |

<a id="updatecustomfieldvalue"></a>
# **UpdateCustomFieldValue**
> Object UpdateCustomFieldValue (string fieldIdOrKey, CustomFieldValueUpdateDetails customFieldValueUpdateDetails, bool generateChangelog = null)

Update custom field value

Updates the value of a custom field on one or more issues.  Apps can only perform this operation on [custom fields](https://developer.atlassian.com/platform/forge/manifest-reference/modules/jira-custom-field/) and [custom field types](https://developer.atlassian.com/platform/forge/manifest-reference/modules/jira-custom-field-type/) declared in their own manifests.  **[Permissions](#permissions) required:** Only the app that owns the custom field or custom field type can update its values with this operation.  The new `write:app-data:jira` OAuth scope is 100% optional now, and not using it won't break your app. However, we recommend adding it to your app's scope list because we will eventually make it mandatory.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **fieldIdOrKey** | **string** | The ID or key of the custom field. For example, &#x60;customfield_10010&#x60;. |  |
| **customFieldValueUpdateDetails** | [**CustomFieldValueUpdateDetails**](CustomFieldValueUpdateDetails.md) |  |  |
| **generateChangelog** | **bool** | Whether to generate a changelog for this update. | [optional] [default to true] |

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
| **400** | Returned if the request is invalid. |  -  |
| **403** | Returned if the request is not authenticated as the app that provided the field. |  -  |
| **404** | Returned if the field is not found. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="updatemultiplecustomfieldvalues"></a>
# **UpdateMultipleCustomFieldValues**
> Object UpdateMultipleCustomFieldValues (MultipleCustomFieldValuesUpdateDetails multipleCustomFieldValuesUpdateDetails, bool generateChangelog = null)

Update custom fields

Updates the value of one or more custom fields on one or more issues. Combinations of custom field and issue should be unique within the request.  Apps can only perform this operation on [custom fields](https://developer.atlassian.com/platform/forge/manifest-reference/modules/jira-custom-field/) and [custom field types](https://developer.atlassian.com/platform/forge/manifest-reference/modules/jira-custom-field-type/) declared in their own manifests.  **[Permissions](#permissions) required:** Only the app that owns the custom field or custom field type can update its values with this operation.  The new `write:app-data:jira` OAuth scope is 100% optional now, and not using it won't break your app. However, we recommend adding it to your app's scope list because we will eventually make it mandatory.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **multipleCustomFieldValuesUpdateDetails** | [**MultipleCustomFieldValuesUpdateDetails**](MultipleCustomFieldValuesUpdateDetails.md) |  |  |
| **generateChangelog** | **bool** | Whether to generate a changelog for this update. | [optional] [default to true] |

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
| **400** | Returned if the request is invalid. |  -  |
| **403** | Returned if the request is not authenticated as the app that provided all the fields. |  -  |
| **404** | Returned if any field is not found. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

