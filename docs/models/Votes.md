# Atlassian.Model.Votes
The details of votes on an issue.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**HasVoted** | **bool** | Whether the user making this request has voted on the issue. | [optional] [readonly] 
**Self** | **string** | The URL of these issue vote details. | [optional] [readonly] 
**Voters** | [**List&lt;User&gt;**](User.md) | List of the users who have voted on this issue. An empty list is returned when the calling user doesn&#39;t have the *View voters and watchers* project permission. | [optional] [readonly] 
**VarVotes** | **long** | The number of votes on the issue. | [optional] [readonly] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

