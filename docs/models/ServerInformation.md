# Atlassian.Model.ServerInformation
Details about the Jira instance.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BaseUrl** | **string** | The base URL of the Jira instance. | [optional] 
**BuildDate** | **DateTime** | The timestamp when the Jira version was built. | [optional] 
**BuildNumber** | **int** | The build number of the Jira version. | [optional] 
**DeploymentType** | **string** | The type of server deployment. This is always returned as *Cloud*. | [optional] 
**DisplayUrl** | **string** | The display URL of the Jira instance. | [optional] 
**DisplayUrlConfluence** | **string** | The display URL of Confluence. | [optional] 
**DisplayUrlServicedeskHelpCenter** | **string** | The display URL of the Servicedesk Help Center. | [optional] 
**HealthChecks** | [**List&lt;HealthCheckResult&gt;**](HealthCheckResult.md) | Jira instance health check results. Deprecated and no longer returned. | [optional] 
**ScmInfo** | **string** | The unique identifier of the Jira version. | [optional] 
**ServerTime** | **DateTime** | The time in Jira when this request was responded to. | [optional] 
**ServerTimeZone** | **string** | The default timezone of the Jira server. In a format known as Olson Time Zones, IANA Time Zones or TZ Database Time Zones. | [optional] 
**ServerTitle** | **string** | The name of the Jira instance. | [optional] 
**VarVersion** | **string** | The version of Jira. | [optional] 
**VersionNumbers** | **List&lt;int&gt;** | The major, minor, and revision version numbers of the Jira version. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

