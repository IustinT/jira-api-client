# Atlassian.Model.RolePayload
The payload used to create a project role. It is optional for CMP projects, as a default role actor will be provided. TMP will add new role actors to the table.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DefaultActors** | [**List&lt;ProjectCreateResourceIdentifier&gt;**](ProjectCreateResourceIdentifier.md) | The default actors for the role. By adding default actors, the role will be added to any future projects created | [optional] 
**Description** | **string** | The description of the role | [optional] 
**Name** | **string** | The name of the role | [optional] 
**OnConflict** | **string** | The strategy to use when there is a conflict with an existing project role. FAIL - Fail execution, this always needs to be unique; USE - Use the existing entity and ignore new entity parameters | [optional] [default to OnConflictEnum.USE]
**Pcri** | [**ProjectCreateResourceIdentifier**](ProjectCreateResourceIdentifier.md) |  | [optional] 
**Type** | **string** | The type of the role. Only used by project-scoped project | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

