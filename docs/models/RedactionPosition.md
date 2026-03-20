# Atlassian.Model.RedactionPosition
Represents the position of the redaction

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ExpectedText** | **string** | The text which will be redacted, encoded using SHA256 hash and Base64 digest | 
**From** | **int** | The start index(inclusive) for the redaction in specified content | 
**To** | **int** | The ending index(exclusive) for the redaction in specified content | 
**AdfPointer** | **string** | The ADF pointer indicating the position of the text to be redacted. This is only required when redacting from rich text(ADF) fields. For plain text fields, this field can be omitted. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

