# Atlassian.Api.ProjectTemplatesApi

All URIs are relative to *https://your-domain.atlassian.net*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**CreateProjectWithCustomTemplate**](ProjectTemplatesApi.md#createprojectwithcustomtemplate) | **POST** /rest/api/3/project-template | Create custom project |
| [**EditTemplate**](ProjectTemplatesApi.md#edittemplate) | **PUT** /rest/api/3/project-template/edit-template | Edit a custom project template |
| [**LiveTemplate**](ProjectTemplatesApi.md#livetemplate) | **GET** /rest/api/3/project-template/live-template | Gets a custom project template |
| [**RemoveTemplate**](ProjectTemplatesApi.md#removetemplate) | **DELETE** /rest/api/3/project-template/remove-template | Deletes a custom project template |
| [**SaveTemplate**](ProjectTemplatesApi.md#savetemplate) | **POST** /rest/api/3/project-template/save-template | Save a custom project template |

<a id="createprojectwithcustomtemplate"></a>
# **CreateProjectWithCustomTemplate**
> void CreateProjectWithCustomTemplate (ProjectCustomTemplateCreateRequestDTO projectCustomTemplateCreateRequestDTO)

Create custom project

Creates a project based on a custom template provided in the request.  The request body should contain the project details and the capabilities that comprise the project:   *  `details` \\- represents the project details settings  *  `template` \\- represents a list of capabilities responsible for creating specific parts of a project  A capability is defined as a unit of configuration for the project you want to create.  This operation is:   *  [asynchronous](#async). Follow the `Location` link in the response header to determine the status of the task and use [Get task](#api-rest-api-3-task-taskId-get) to obtain subsequent updates.  ***Note: This API is only supported for Jira Enterprise edition.***


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **projectCustomTemplateCreateRequestDTO** | [**ProjectCustomTemplateCreateRequestDTO**](ProjectCustomTemplateCreateRequestDTO.md) | The JSON payload containing the project details and capabilities |  |

### Return type

void (empty response body)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **303** | The project creation task has been queued for execution |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="edittemplate"></a>
# **EditTemplate**
> Object EditTemplate (EditTemplateRequest editTemplateRequest)

Edit a custom project template

Edit custom template  This API endpoint allows you to edit an existing customised template.  ***Note: Custom Templates are only supported for Jira Enterprise edition.***


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **editTemplateRequest** | [**EditTemplateRequest**](EditTemplateRequest.md) | The object containing the updated template details: name, description |  |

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
| **200** | 200 response |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="livetemplate"></a>
# **LiveTemplate**
> ProjectTemplateModel LiveTemplate (string projectId = null, string templateKey = null)

Gets a custom project template

Get custom template  This API endpoint allows you to get a live custom project template details by either templateKey or projectId  ***Note: Custom Templates are only supported for Jira Enterprise edition.***


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **projectId** | **string** | optional - The \\{@link String\\} containing the project key linked to the custom template to retrieve | [optional]  |
| **templateKey** | **string** | optional - The \\{@link String\\} containing the key of the custom template to retrieve | [optional]  |

### Return type

[**ProjectTemplateModel**](ProjectTemplateModel.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | 200 response |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="removetemplate"></a>
# **RemoveTemplate**
> Object RemoveTemplate (string templateKey)

Deletes a custom project template

Remove custom template  This API endpoint allows you to remove a specified customised template  ***Note: Custom Templates are only supported for Jira Enterprise edition.***


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **templateKey** | **string** | The \\{@link String\\} containing the key of the custom template to remove |  |

### Return type

**Object**

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | 200 response |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="savetemplate"></a>
# **SaveTemplate**
> SaveTemplateResponse SaveTemplate (SaveTemplateRequest saveTemplateRequest)

Save a custom project template

Save custom template  This API endpoint allows you to save a customised template  ***Note: Custom Templates are only supported for Jira Enterprise edition.***


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **saveTemplateRequest** | [**SaveTemplateRequest**](SaveTemplateRequest.md) | The object containing the template basic details: name, description |  |

### Return type

[**SaveTemplateResponse**](SaveTemplateResponse.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | 200 response |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

