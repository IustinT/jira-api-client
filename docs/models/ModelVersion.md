# Atlassian.Model.ModelVersion
Details about a project version.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Approvers** | [**List&lt;VersionApprover&gt;**](VersionApprover.md) | If the expand option &#x60;approvers&#x60; is used, returns a list containing the approvers for this version. | [optional] [readonly] 
**Archived** | **bool** | Indicates that the version is archived. Optional when creating or updating a version. | [optional] 
**Description** | **string** | The description of the version. Optional when creating or updating a version. The maximum size is 16,384 bytes. | [optional] 
**Driver** | **string** | If the expand option &#x60;driver&#x60; is used, returns the Atlassian account ID of the driver. | [optional] [readonly] 
**Expand** | **string** | Use [expand](em&gt;#expansion) to include additional information about version in the response. This parameter accepts a comma-separated list. Expand options include:   *  &#x60;operations&#x60; Returns the list of operations available for this version.  *  &#x60;issuesstatus&#x60; Returns the count of issues in this version for each of the status categories *to do*, *in progress*, *done*, and *unmapped*. The *unmapped* property contains a count of issues with a status other than *to do*, *in progress*, and *done*.  *  &#x60;driver&#x60; Returns the Atlassian account ID of the version driver.  *  &#x60;approvers&#x60; Returns a list containing approvers for this version.  Optional for create and update. | [optional] 
**Id** | **string** | The ID of the version. | [optional] [readonly] 
**IssuesStatusForFixVersion** | [**VersionIssuesStatus**](VersionIssuesStatus.md) | If the expand option &#x60;issuesstatus&#x60; is used, returns the count of issues in this version for each of the status categories *to do*, *in progress*, *done*, and *unmapped*. The *unmapped* property contains a count of issues with a status other than *to do*, *in progress*, and *done*. | [optional] [readonly] 
**MoveUnfixedIssuesTo** | **string** | The URL of the self link to the version to which all unfixed issues are moved when a version is released. Not applicable when creating a version. Optional when updating a version. | [optional] 
**Name** | **string** | The unique name of the version. Required when creating a version. Optional when updating a version. The maximum length is 255 characters. | [optional] 
**Operations** | [**List&lt;SimpleLink&gt;**](SimpleLink.md) | If the expand option &#x60;operations&#x60; is used, returns the list of operations available for this version. | [optional] [readonly] 
**Overdue** | **bool** | Indicates that the version is overdue. | [optional] [readonly] 
**Project** | **string** | Deprecated. Use &#x60;projectId&#x60;. | [optional] 
**ProjectId** | **long** | The ID of the project to which this version is attached. Required when creating a version. Not applicable when updating a version. | [optional] 
**ReleaseDate** | **DateOnly** | The release date of the version. Expressed in ISO 8601 format (yyyy-mm-dd). Optional when creating or updating a version. | [optional] 
**Released** | **bool** | Indicates that the version is released. If the version is released a request to release again is ignored. Not applicable when creating a version. Optional when updating a version. | [optional] 
**Self** | **string** | The URL of the version. | [optional] [readonly] 
**StartDate** | **DateOnly** | The start date of the version. Expressed in ISO 8601 format (yyyy-mm-dd). Optional when creating or updating a version. | [optional] 
**UserReleaseDate** | **string** | The date on which work on this version is expected to finish, expressed in the instance&#39;s *Day/Month/Year Format* date format. | [optional] [readonly] 
**UserStartDate** | **string** | The date on which work on this version is expected to start, expressed in the instance&#39;s *Day/Month/Year Format* date format. | [optional] [readonly] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

