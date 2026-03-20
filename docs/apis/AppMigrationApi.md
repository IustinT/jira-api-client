# Atlassian.Api.AppMigrationApi

All URIs are relative to *https://your-domain.atlassian.net*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**AppIssueFieldValueUpdateResourceUpdateIssueFieldsPut**](AppMigrationApi.md#appissuefieldvalueupdateresourceupdateissuefieldsput) | **PUT** /rest/atlassian-connect/1/migration/field | Bulk update custom field value |
| [**MigrationResourceUpdateEntityPropertiesValuePut**](AppMigrationApi.md#migrationresourceupdateentitypropertiesvalueput) | **PUT** /rest/atlassian-connect/1/migration/properties/{entityType} | Bulk update entity properties |
| [**MigrationResourceWorkflowRuleSearchPost**](AppMigrationApi.md#migrationresourceworkflowrulesearchpost) | **POST** /rest/atlassian-connect/1/migration/workflow/rule/search | Get workflow transition rule configurations |

<a id="appissuefieldvalueupdateresourceupdateissuefieldsput"></a>
# **AppIssueFieldValueUpdateResourceUpdateIssueFieldsPut**
> Object AppIssueFieldValueUpdateResourceUpdateIssueFieldsPut (Guid atlassianTransferId, ConnectCustomFieldValues connectCustomFieldValues)

Bulk update custom field value

Updates the value of a custom field added by Connect apps on one or more issues. The values of up to 200 custom fields can be updated.  **[Permissions](#permissions) required:** Only Connect apps can make this request


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **atlassianTransferId** | **Guid** | The ID of the transfer. |  |
| **connectCustomFieldValues** | [**ConnectCustomFieldValues**](ConnectCustomFieldValues.md) |  |  |

### Return type

**Object**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if the request is invalid. |  -  |
| **403** | Returned if: * the transfer ID is not found. * the authorisation credentials are incorrect or missing. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="migrationresourceupdateentitypropertiesvalueput"></a>
# **MigrationResourceUpdateEntityPropertiesValuePut**
> void MigrationResourceUpdateEntityPropertiesValuePut (Guid atlassianTransferId, string entityType, List<EntityPropertyDetails> entityPropertyDetails)

Bulk update entity properties

Updates the values of multiple entity properties for an object, up to 50 updates per request. This operation is for use by Connect apps during app migration.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **atlassianTransferId** | **Guid** | The app migration transfer ID. |  |
| **entityType** | **string** | The type indicating the object that contains the entity properties. |  |
| **entityPropertyDetails** | [**List&lt;EntityPropertyDetails&gt;**](EntityPropertyDetails.md) |  |  |

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if the request is not valid. |  -  |
| **403** | Returned if the authorisation credentials are incorrect or missing. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="migrationresourceworkflowrulesearchpost"></a>
# **MigrationResourceWorkflowRuleSearchPost**
> WorkflowRulesSearchDetails MigrationResourceWorkflowRuleSearchPost (Guid atlassianTransferId, WorkflowRulesSearch workflowRulesSearch)

Get workflow transition rule configurations

Returns configurations for workflow transition rules migrated from server to cloud and owned by the calling Connect app.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **atlassianTransferId** | **Guid** | The app migration transfer ID. |  |
| **workflowRulesSearch** | [**WorkflowRulesSearch**](WorkflowRulesSearch.md) |  |  |

### Return type

[**WorkflowRulesSearchDetails**](WorkflowRulesSearchDetails.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful. |  -  |
| **400** | Returned if the request is not valid. |  -  |
| **403** | Returned if the authorisation credentials are incorrect or missing. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

