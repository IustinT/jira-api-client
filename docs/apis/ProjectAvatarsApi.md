# Atlassian.Api.ProjectAvatarsApi

All URIs are relative to *https://your-domain.atlassian.net*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**CreateProjectAvatar**](ProjectAvatarsApi.md#createprojectavatar) | **POST** /rest/api/3/project/{projectIdOrKey}/avatar2 | Load project avatar |
| [**DeleteProjectAvatar**](ProjectAvatarsApi.md#deleteprojectavatar) | **DELETE** /rest/api/3/project/{projectIdOrKey}/avatar/{id} | Delete project avatar |
| [**GetAllProjectAvatars**](ProjectAvatarsApi.md#getallprojectavatars) | **GET** /rest/api/3/project/{projectIdOrKey}/avatars | Get all project avatars |
| [**UpdateProjectAvatar**](ProjectAvatarsApi.md#updateprojectavatar) | **PUT** /rest/api/3/project/{projectIdOrKey}/avatar | Set project avatar |

<a id="createprojectavatar"></a>
# **CreateProjectAvatar**
> Avatar CreateProjectAvatar (string projectIdOrKey, Object body, int x = null, int y = null, int size = null)

Load project avatar

Loads an avatar for a project.  Specify the avatar's local file location in the body of the request. Also, include the following headers:   *  `X-Atlassian-Token: no-check` To prevent XSRF protection blocking the request, for more information see [Special Headers](#special-request-headers).  *  `Content-Type: image/image type` Valid image types are JPEG, GIF, or PNG.  For example:   `curl - -request POST `  `- -user email@example.com:<api_token> `  `- -header 'X-Atlassian-Token: no-check' `  `- -header 'Content-Type: image/< image_type>' `  `- -data-binary \"<@/path/to/file/with/your/avatar>\" `  `- -url 'https://your-domain.atlassian.net/rest/api/3/project/{projectIdOrKey}/avatar2'`  The avatar is cropped to a square. If no crop parameters are specified, the square originates at the top left of the image. The length of the square's sides is set to the smaller of the height or width of the image.  The cropped image is then used to create avatars of 16x16, 24x24, 32x32, and 48x48 in size.  After creating the avatar use [Set project avatar](#api-rest-api-3-project-projectIdOrKey-avatar-put) to set it as the project's displayed avatar.  **[Permissions](#permissions) required:** *Administer projects* [project permission](https://confluence.atlassian.com/x/yodKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **projectIdOrKey** | **string** | The ID or (case-sensitive) key of the project. |  |
| **body** | **Object** |  |  |
| **x** | **int** | The X coordinate of the top-left corner of the crop region. | [optional] [default to 0] |
| **y** | **int** | The Y coordinate of the top-left corner of the crop region. | [optional] [default to 0] |
| **size** | **int** | The length of each side of the crop region. | [optional] [default to 0] |

### Return type

[**Avatar**](Avatar.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Returned if the request is successful. |  -  |
| **400** | Returned if:   *  an image isn&#39;t included in the request.  *  the image type is unsupported.  *  the crop parameters extend the crop area beyond the edge of the image. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have permission to administer the project or an anonymous call is made to the operation. |  -  |
| **404** | Returned if the project is not found or the user does not have permission to view the project. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="deleteprojectavatar"></a>
# **DeleteProjectAvatar**
> void DeleteProjectAvatar (string projectIdOrKey, long id)

Delete project avatar

Deletes a custom avatar from a project. Note that system avatars cannot be deleted.  **[Permissions](#permissions) required:** *Administer projects* [project permission](https://confluence.atlassian.com/x/yodKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **projectIdOrKey** | **string** | The project ID or (case-sensitive) key. |  |
| **id** | **long** | The ID of the avatar. |  |

### Return type

void (empty response body)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Returned if the request is successful. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the avatar is a system avatar or the user does not have permission to administer the project. |  -  |
| **404** | Returned if the project or avatar is not found or the user does not have permission to view the project. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getallprojectavatars"></a>
# **GetAllProjectAvatars**
> ProjectAvatars GetAllProjectAvatars (string projectIdOrKey)

Get all project avatars

Returns all project avatars, grouped by system and custom avatars.  This operation can be accessed anonymously.  **[Permissions](#permissions) required:** *Browse projects* [project permission](https://confluence.atlassian.com/x/yodKLg) for the project.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **projectIdOrKey** | **string** | The ID or (case-sensitive) key of the project. |  |

### Return type

[**ProjectAvatars**](ProjectAvatars.md)

### Authorization

[OAuth2](../README.md#OAuth2), [basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if request is successful. |  -  |
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **404** | Returned if the project is not found or the user does not have permission to view the project. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="updateprojectavatar"></a>
# **UpdateProjectAvatar**
> Object UpdateProjectAvatar (string projectIdOrKey, Avatar avatar)

Set project avatar

Sets the avatar displayed for a project.  Use [Load project avatar](#api-rest-api-3-project-projectIdOrKey-avatar2-post) to store avatars against the project, before using this operation to set the displayed avatar.  **[Permissions](#permissions) required:** *Administer projects* [project permission](https://confluence.atlassian.com/x/yodKLg).


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **projectIdOrKey** | **string** | The ID or (case-sensitive) key of the project. |  |
| **avatar** | [**Avatar**](Avatar.md) |  |  |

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
| **401** | Returned if the authentication credentials are incorrect or missing. |  -  |
| **403** | Returned if the user does not have permission to administer the project. |  -  |
| **404** | Returned if the project or avatar is not found or the user does not have permission to view the project. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

