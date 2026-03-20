# Atlassian.Model.Project
Details about a project.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Archived** | **bool** | Whether the project is archived. | [optional] [readonly] 
**ArchivedBy** | [**User**](User.md) | The user who archived the project. | [optional] [readonly] 
**ArchivedDate** | **DateTime** | The date when the project was archived. | [optional] [readonly] 
**AssigneeType** | **string** | The default assignee when creating issues for this project. | [optional] [readonly] 
**AvatarUrls** | [**AvatarUrlsBean**](AvatarUrlsBean.md) | The URLs of the project&#39;s avatars. | [optional] [readonly] 
**Components** | [**List&lt;ProjectComponent&gt;**](ProjectComponent.md) | List of the components contained in the project. | [optional] [readonly] 
**Deleted** | **bool** | Whether the project is marked as deleted. | [optional] [readonly] 
**DeletedBy** | [**User**](User.md) | The user who marked the project as deleted. | [optional] [readonly] 
**DeletedDate** | **DateTime** | The date when the project was marked as deleted. | [optional] [readonly] 
**Description** | **string** | A brief description of the project. | [optional] [readonly] 
**Email** | **string** | An email address associated with the project. | [optional] 
**Expand** | **string** | Expand options that include additional project details in the response. | [optional] [readonly] 
**Favourite** | **bool** | Whether the project is selected as a favorite. | [optional] 
**Id** | **string** | The ID of the project. | [optional] 
**Insight** | [**ProjectInsight**](ProjectInsight.md) | Insights about the project. | [optional] [readonly] 
**IsPrivate** | **bool** | Whether the project is private from the user&#39;s perspective. This means the user can&#39;t see the project or any associated issues. | [optional] [readonly] 
**IssueTypeHierarchy** | [**Hierarchy**](Hierarchy.md) | The issue type hierarchy for the project. | [optional] [readonly] 
**IssueTypes** | [**List&lt;IssueTypeDetails&gt;**](IssueTypeDetails.md) | List of the issue types available in the project. | [optional] [readonly] 
**Key** | **string** | The key of the project. | [optional] [readonly] 
**LandingPageInfo** | [**ProjectLandingPageInfo**](ProjectLandingPageInfo.md) | The project landing page info. | [optional] [readonly] 
**Lead** | [**User**](User.md) | The username of the project lead. | [optional] [readonly] 
**Name** | **string** | The name of the project. | [optional] [readonly] 
**Permissions** | [**ProjectPermissions**](ProjectPermissions.md) | User permissions on the project | [optional] [readonly] 
**ProjectCategory** | [**ProjectCategory**](ProjectCategory.md) | The category the project belongs to. | [optional] [readonly] 
**ProjectTypeKey** | **string** | The [project type](https://confluence.atlassian.com/x/GwiiLQ#Jiraapplicationsoverview-Productfeaturesandprojecttypes) of the project. | [optional] [readonly] 
**Properties** | **Dictionary&lt;string, Object&gt;** | Map of project properties | [optional] [readonly] 
**RetentionTillDate** | **DateTime** | The date when the project is deleted permanently. | [optional] [readonly] 
**Roles** | **Dictionary&lt;string, string&gt;** | The name and self URL for each role defined in the project. For more information, see [Create project role](#api-rest-api-3-role-post). | [optional] [readonly] 
**Self** | **string** | The URL of the project details. | [optional] [readonly] 
**Simplified** | **bool** | Whether the project is simplified. | [optional] [readonly] 
**Style** | **string** | The type of the project. | [optional] [readonly] 
**Url** | **string** | A link to information about this project, such as project documentation. | [optional] [readonly] 
**Uuid** | **Guid** | Unique ID for next-gen projects. | [optional] [readonly] 
**Versions** | [**List&lt;ModelVersion&gt;**](ModelVersion.md) | The versions defined in the project. For more information, see [Create version](#api-rest-api-3-version-post). | [optional] [readonly] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

