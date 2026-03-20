# Atlassian.Api.IssueRedactionApi

All URIs are relative to *https://your-domain.atlassian.net*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**GetRedactionStatus**](IssueRedactionApi.md#getredactionstatus) | **GET** /rest/api/3/redact/status/{jobId} | Get redaction status |
| [**Redact**](IssueRedactionApi.md#redact) | **POST** /rest/api/3/redact | Redact |

<a id="getredactionstatus"></a>
# **GetRedactionStatus**
> RedactionJobStatusResponse GetRedactionStatus (string jobId)

Get redaction status

Retrieves the current status of a redaction job ID.  The jobStatus will be one of the following:   *  IN\\_PROGRESS - The redaction job is currently in progress  *  COMPLETED - The redaction job has completed successfully.  *  PENDING - The redaction job has not started yet


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **jobId** | **string** | Redaction job id |  |

### Return type

[**RedactionJobStatusResponse**](RedactionJobStatusResponse.md)

### Authorization

[basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Returned if the job status is successfully retrieved. |  -  |
| **403** | Returned if the AGP subscription is not present. |  -  |
| **404** | Returned if the job id is not found. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="redact"></a>
# **Redact**
> Guid Redact (BulkRedactionRequest bulkRedactionRequest)

Redact

Submit a job to redact issue field data. This will trigger the redaction of the data in the specified fields asynchronously.  The redaction status can be polled using the job id.


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **bulkRedactionRequest** | [**BulkRedactionRequest**](BulkRedactionRequest.md) | List of redaction requests |  |

### Return type

**Guid**

### Authorization

[basicAuth](../README.md#basicAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Returned if the job submission is successful. The response contains the job id. |  -  |
| **400** | Returned if the redaction request is invalid. |  -  |
| **401** | Returned if the user / app is not authorised to redact data |  -  |
| **403** | Returned if the AGP subscription is not present. |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

