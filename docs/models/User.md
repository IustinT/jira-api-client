# Atlassian.Model.User
A user with details as permitted by the user's Atlassian Account privacy settings. However, be aware of these exceptions:   *  User record deleted from Atlassian: This occurs as the result of a right to be forgotten request. In this case, `displayName` provides an indication and other parameters have default values or are blank (for example, email is blank).  *  User record corrupted: This occurs as a results of events such as a server import and can only happen to deleted users. In this case, `accountId` returns *unknown* and all other parameters have fallback values.  *  User record unavailable: This usually occurs due to an internal service outage. In this case, all parameters have fallback values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AccountId** | **string** | The account ID of the user, which uniquely identifies the user across all Atlassian products. For example, *5b10ac8d82e05b22cc7d4ef5*. Required in requests. | [optional] 
**AccountType** | **string** | The user account type. Can take the following values:   *  &#x60;atlassian&#x60; regular Atlassian user account  *  &#x60;app&#x60; system account used for Connect applications and OAuth to represent external systems  *  &#x60;customer&#x60; Jira Service Desk account representing an external service desk | [optional] [readonly] 
**Active** | **bool** | Whether the user is active. | [optional] [readonly] 
**AppType** | **string** | The app type of the user account when accountType is &#39;app&#39;. Can take the following values:   *  &#x60;service&#x60; Service Account  *  &#x60;agent&#x60; Rovo Agent Account  *  &#x60;unknown&#x60; Unknown app type | [optional] [readonly] 
**ApplicationRoles** | [**SimpleListWrapperApplicationRole**](SimpleListWrapperApplicationRole.md) | The application roles the user is assigned to. | [optional] [readonly] 
**AvatarUrls** | [**AvatarUrlsBean**](AvatarUrlsBean.md) | The avatars of the user. | [optional] [readonly] 
**DisplayName** | **string** | The display name of the user. Depending on the user’s privacy setting, this may return an alternative value. | [optional] [readonly] 
**EmailAddress** | **string** | The email address of the user. Depending on the user’s privacy setting, this may be returned as null. | [optional] [readonly] 
**Expand** | **string** | Expand options that include additional user details in the response. | [optional] [readonly] 
**Groups** | [**SimpleListWrapperGroupName**](SimpleListWrapperGroupName.md) | The groups that the user belongs to. | [optional] [readonly] 
**Guest** | **bool** | Whether the user is a guest. | [optional] [readonly] 
**Key** | **string** | This property is no longer available and will be removed from the documentation soon. See the [deprecation notice](https://developer.atlassian.com/cloud/jira/platform/deprecation-notice-user-privacy-api-migration-guide/) for details. | [optional] 
**Locale** | **string** | The locale of the user. Depending on the user’s privacy setting, this may be returned as null. | [optional] [readonly] 
**Name** | **string** | This property is no longer available and will be removed from the documentation soon. See the [deprecation notice](https://developer.atlassian.com/cloud/jira/platform/deprecation-notice-user-privacy-api-migration-guide/) for details. | [optional] 
**Self** | **string** | The URL of the user. | [optional] [readonly] 
**VarTimeZone** | **string** | The time zone specified in the user&#39;s profile. If the user&#39;s time zone is not visible to the current user (due to user&#39;s profile setting), or if a time zone has not been set, the instance&#39;s default time zone will be returned. | [optional] [readonly] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

