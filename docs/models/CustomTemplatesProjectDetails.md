# Atlassian.Model.CustomTemplatesProjectDetails
Project Details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccessLevel** | **string** | The access level of the project. Only used by team-managed project | [optional] 
**AdditionalProperties** | **Dictionary&lt;string, string&gt;** | Additional properties of the project | [optional] 
**AssigneeType** | **string** | The default assignee when creating issues in the project | [optional] 
**AvatarId** | **long** | The ID of the project&#39;s avatar. Use the \\[Get project avatars\\](\\#api-rest-api-3-project-projectIdOrKey-avatar-get) operation to list the available avatars in a project. | [optional] 
**CategoryId** | **long** | The ID of the project&#39;s category. A complete list of category IDs is found using the [Get all project categories](#api-rest-api-3-projectCategory-get) operation. | [optional] 
**Description** | **string** | Brief description of the project | [optional] 
**EnableComponents** | **bool** | Whether components are enabled for the project. Only used by company-managed project | [optional] [default to false]
**Key** | **string** | Project keys must be unique and start with an uppercase letter followed by one or more uppercase alphanumeric characters. The maximum length is 10 characters. | [optional] 
**Language** | **string** | The default language for the project | [optional] 
**LeadAccountId** | **string** | The account ID of the project lead. Either &#x60;lead&#x60; or &#x60;leadAccountId&#x60; must be set when creating a project. Cannot be provided with &#x60;lead&#x60;. | [optional] 
**Name** | **string** | Name of the project | [optional] 
**Url** | **string** | A link to information about this project, such as project documentation | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

