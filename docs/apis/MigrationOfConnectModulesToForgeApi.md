# Atlassian.Api.MigrationOfConnectModulesToForgeApi

All URIs are relative to *https://your-domain.atlassian.net*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**ConnectToForgeMigrationFetchTaskResourceFetchMigrationTaskGet**](MigrationOfConnectModulesToForgeApi.md#connecttoforgemigrationfetchtaskresourcefetchmigrationtaskget) | **GET** /rest/atlassian-connect/1/migration/{connectKey}/{jiraIssueFieldsKey}/task | Get Connect issue field migration task |
| [**ConnectToForgeMigrationTaskSubmissionResourceSubmitTaskPost**](MigrationOfConnectModulesToForgeApi.md#connecttoforgemigrationtasksubmissionresourcesubmittaskpost) | **POST** /rest/atlassian-connect/1/migration/{connectKey}/{jiraIssueFieldsKey}/task | Submit Connect issue field migration task |

<a id="connecttoforgemigrationfetchtaskresourcefetchmigrationtaskget"></a>
# **ConnectToForgeMigrationFetchTaskResourceFetchMigrationTaskGet**
> TaskProgress ConnectToForgeMigrationFetchTaskResourceFetchMigrationTaskGet (string connectKey, string jiraIssueFieldsKey)

Get Connect issue field migration task

Returns the details of a Connect issue field's migration to Forge.  When migrating a Connect app to Forge, [Issue Field](https://developer.atlassian.com/cloud/jira/software/modules/issue-field/) modules must be converted to [Custom field](https://developer.atlassian.com/platform/forge/manifest-reference/modules/jira-custom-field/). When the Forge version of the app is installed, Forge creates a [background task](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-tasks/#api-group-tasks) to track the migration of field data across. This endpoint returns the status and other details of that background task.  For more details, see [Jira modules > Jira Custom Fields](https://developer.atlassian.com/platform/adopting-forge-from-connect/migrate-jira-custom-fields/).  **[Permissions](#permissions) required:** Only Connect and Forge apps can make this request.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **connectKey** | **string** | The key of the Connect app that contains the Jira issue field being migrated. |  |
| **jiraIssueFieldsKey** | **string** | The module key of the Connect issue field being migrated. |  |

### Return type

[**TaskProgress**](TaskProgress.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the request is successful and a migration task is found. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **404** | Returned if: * no migrated Forge module with the given key is found. * no ongoing migration task exists for the custom field. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="connecttoforgemigrationtasksubmissionresourcesubmittaskpost"></a>
# **ConnectToForgeMigrationTaskSubmissionResourceSubmitTaskPost**
> void ConnectToForgeMigrationTaskSubmissionResourceSubmitTaskPost (string connectKey, string jiraIssueFieldsKey)

Submit Connect issue field migration task

Submits a request to trigger migration of connect issue field to its Forge custom field counterpart.  When migrating a Connect app to Forge, [Issue Field](https://developer.atlassian.com/cloud/jira/software/modules/issue-field/) modules must be converted to [Custom field](https://developer.atlassian.com/platform/forge/manifest-reference/modules/jira-custom-field/) modules. This endpoint triggers the background migration of field data. Use the GET endpoint to retrieve the status and progress of the task.  For more details, see [Jira modules > Jira Custom Fields](https://developer.atlassian.com/platform/adopting-forge-from-connect/migrate-jira-custom-fields/).  **[Permissions](#permissions) required:** Only Connect and Forge apps can make this request.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **connectKey** | **string** | The key of the Connect app that contains the Jira issue field being migrated. |  |
| **jiraIssueFieldsKey** | **string** | The module key of the Connect issue field being migrated. |  |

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
| **202** | Returned if the migration task was submitted successfully. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **404** | Returned if no migrated Forge module with the given key is found. |  -  |
| **409** | Returned if a migration task is already in progress for the field. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

