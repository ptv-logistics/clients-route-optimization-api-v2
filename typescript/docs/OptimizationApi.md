# OptimizationApi

All URIs are relative to *https://api.myptv.com/routeoptimization/optiflow/v1*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**changeOptimizationRequest**](OptimizationApi.md#changeoptimizationrequest) | **POST** /optimizations/{id}/change-request |  |
| [**continueOptimization**](OptimizationApi.md#continueoptimization) | **POST** /optimizations/{id}/continue |  |
| [**deleteOptimization**](OptimizationApi.md#deleteoptimization) | **DELETE** /optimizations/{id} |  |
| [**getOptimizationProgress**](OptimizationApi.md#getoptimizationprogress) | **GET** /optimizations/{id}/progress |  |
| [**getOptimizationRequest**](OptimizationApi.md#getoptimizationrequest) | **GET** /optimizations/{id}/request |  |
| [**getOptimizationResult**](OptimizationApi.md#getoptimizationresult) | **GET** /optimizations/{id} |  |
| [**getRevisionRequest**](OptimizationApi.md#getrevisionrequest) | **GET** /optimizations/{id}/revisions/{revisionId}/request |  |
| [**getRevisionResult**](OptimizationApi.md#getrevisionresult) | **GET** /optimizations/{id}/revisions/{revisionId} |  |
| [**getScheduleOrdersResult**](OptimizationApi.md#getscheduleordersresult) | **GET** /optimizations/{id}/schedule-orders/{scheduleOrdersId} |  |
| [**listOptimizations**](OptimizationApi.md#listoptimizations) | **GET** /optimizations |  |
| [**listRevisions**](OptimizationApi.md#listrevisions) | **GET** /optimizations/{id}/revisions |  |
| [**scheduleOrders**](OptimizationApi.md#scheduleorders) | **POST** /optimizations/{id}/schedule-orders |  |
| [**setCurrentRevision**](OptimizationApi.md#setcurrentrevision) | **PUT** /optimizations/{id}/revisions/current |  |
| [**startOptimization**](OptimizationApi.md#startoptimization) | **POST** /optimizations |  |
| [**stopOptimization**](OptimizationApi.md#stopoptimization) | **POST** /optimizations/{id}/stop |  |
| [**unscheduleOrders**](OptimizationApi.md#unscheduleorders) | **POST** /optimizations/{id}/unschedule-orders |  |
| [**updateOptimizationMetadata**](OptimizationApi.md#updateoptimizationmetadata) | **PATCH** /optimizations/{id}/metadata |  |



## changeOptimizationRequest

> RouteOptimizationOptimizationResult changeOptimizationRequest(id, routeOptimizationChangedOptimizationRequest, longPollingDuration, expectedCurrentRevisionId)



**This operation is in an experimental state and may change at any time.**  Changes the request of the optimization and creates a new revision of it in which the routes of the current result are preserved as far as the changed request allows. The current revision of the optimization must have succeeded, or failed unless it is a failed change of the optimization request. A failed current revision is planned from the request and result it started from. The new revision automatically becomes the current one. Use this endpoint to react to a change in your planning, such as a cancelled order, an unavailable vehicle or a shifted time window, without throwing away the routes that were already planned.  The changed request replaces the planning data of the optimization completely, so everything that should remain unchanged has to be provided again. The settings of the optimization are not part of it and remain unchanged, and neither is its metadata; use the *updateOptimizationMetadata* endpoint to change the metadata.  The new revision starts from the routes of the current result and cleans them up against the changed request. The routes are not optimized any further, so the new revision describes the existing plan under the changed request and nothing else.  The cleanup removes whatever the changed request can no longer express, such as: - the tasks of orders that are no longer part of the request. If only one task of a pickup-delivery order no longer fits, both of its tasks are removed. - the routes of vehicles, and the routes of driver shifts, that are no longer part of the request. - the orders whose time slot, depot or compartment was removed or is no longer allowed, or whose type or loaded state changed. - the routes of vehicles whose resources no longer match what the vehicle requires.  Orders that were added and orders that were already unscheduled are left unscheduled. Everything else stays on its route, even if it now violates a constraint: those violations are reported in the result, so no order is unscheduled without being asked for. Use the *unscheduleOrders* endpoint to remove specific orders, or the *continueOptimization* endpoint with a reconstruction policy that cleans up violations and a &#x60;duration&#x60; of 0 to remove all orders causing violations without optimizing any further.  The new revision is calculated asynchronously, but the response already carries the result of the optimization: use &#x60;longPollingDuration&#x60; to wait for that revision to complete within this same call. The same result can be retrieved again at any time from the *getOptimizationResult* endpoint.  Use &#x60;expectedCurrentRevisionId&#x60; to make this call conditional on the current revision of the optimization, so it fails with a conflict instead of changing the request of a result the request was not based on.  Zstd or Gzip-encoded content is supported in the request body and returned in the response if accepted by the client.

### Example

```ts
import {
  Configuration,
  OptimizationApi,
} from '';
import type { ChangeOptimizationRequestRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: apiKeyAuth
    apiKey: "YOUR API KEY",
  });
  const api = new OptimizationApi(config);

  const body = {
    // string | A unique identifier of the optimization.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // RouteOptimizationChangedOptimizationRequest | The changed request of the optimization.
    routeOptimizationChangedOptimizationRequest: ...,
    // number | Optional long-polling duration [s]. When set to a positive value, the request waits up to this many seconds and returns early as soon as the new revision finishes or new intermediate results become available. When omitted or set to 0, the result is returned immediately, before the new revision has had a chance to finish. (optional)
    longPollingDuration: 56,
    // string | Optional precondition on the current revision of the optimization. When set, the request of the optimization is only changed if the current revision of the optimization is the one identified by this value, and a conflict is returned otherwise. Use it to make sure the request is changed for the result the change was based on. The identifier of the current revision is returned by the *listRevisions* operation. When omitted, no precondition is checked. (optional)
    expectedCurrentRevisionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies ChangeOptimizationRequestRequest;

  try {
    const data = await api.changeOptimizationRequest(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | A unique identifier of the optimization. | [Defaults to `undefined`] |
| **routeOptimizationChangedOptimizationRequest** | [RouteOptimizationChangedOptimizationRequest](RouteOptimizationChangedOptimizationRequest.md) | The changed request of the optimization. | |
| **longPollingDuration** | `number` | Optional long-polling duration [s]. When set to a positive value, the request waits up to this many seconds and returns early as soon as the new revision finishes or new intermediate results become available. When omitted or set to 0, the result is returned immediately, before the new revision has had a chance to finish. | [Optional] [Defaults to `0`] |
| **expectedCurrentRevisionId** | `string` | Optional precondition on the current revision of the optimization. When set, the request of the optimization is only changed if the current revision of the optimization is the one identified by this value, and a conflict is returned otherwise. Use it to make sure the request is changed for the result the change was based on. The identifier of the current revision is returned by the *listRevisions* operation. When omitted, no precondition is checked. | [Optional] [Defaults to `undefined`] |

### Return type

[**RouteOptimizationOptimizationResult**](RouteOptimizationOptimizationResult.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | A new revision of the optimization has been created with the changed request and its result is provided. |  -  |
| **0** | Response on failure. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## continueOptimization

> RouteOptimizationOptimizationResult continueOptimization(id, routeOptimizationContinueOptimizationRequest, longPollingDuration, expectedCurrentRevisionId)



**This operation is in an experimental state and may change at any time.**  Continues the optimization and creates a new revision of it that starts from the routes of the current result. The current revision of the optimization must have succeeded, or failed unless it is a failed change of the optimization request. A failed current revision is planned from the request and result it started from. The new revision automatically becomes the current one. Use this endpoint to spend more optimization time on a result you already have, for example after an optimization was stopped early. The request of the optimization is not changed, only the settings it is optimized with; use the *changeOptimizationRequest* endpoint to continue with changed data instead. Zstd or Gzip-encoded content is supported in the request body and returned in the response if accepted by the client.  Before the optimization continues, the routes of the current result are reconstructed. Orders that cause a constraint violation are removed from their route by default, so that the optimization can improve that route again. Set &#x60;reconstructionPolicy.violations&#x60; of a route in &#x60;routes&#x60; to &#x60;RETAIN&#x60; to keep the orders causing violations on its route instead; the violations are then reported in the result.  The new revision is calculated asynchronously, but the response already carries the result of the optimization: use &#x60;longPollingDuration&#x60; to wait for that revision to complete within this same call. The same result can be retrieved again at any time from the *getOptimizationResult* endpoint. Check your individual price plan or contract to see whether or not you may continue optimizations.

### Example

```ts
import {
  Configuration,
  OptimizationApi,
} from '';
import type { ContinueOptimizationRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: apiKeyAuth
    apiKey: "YOUR API KEY",
  });
  const api = new OptimizationApi(config);

  const body = {
    // string | A unique identifier of the optimization.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // RouteOptimizationContinueOptimizationRequest | The settings to continue the optimization with.
    routeOptimizationContinueOptimizationRequest: ...,
    // number | Optional long-polling duration [s]. When set to a positive value, the request waits up to this many seconds and returns early as soon as the new revision finishes or new intermediate results become available. When omitted or set to 0, the result is returned immediately, before the new revision has had a chance to finish. (optional)
    longPollingDuration: 56,
    // string | Optional precondition on the current revision of the optimization. When set, the optimization is only continued if the current revision of the optimization is the one identified by this value, and a conflict is returned otherwise. Use it to make sure the optimization is continued from the result the request was based on. The identifier of the current revision is returned by the *listRevisions* operation. When omitted, no precondition is checked. (optional)
    expectedCurrentRevisionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies ContinueOptimizationRequest;

  try {
    const data = await api.continueOptimization(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | A unique identifier of the optimization. | [Defaults to `undefined`] |
| **routeOptimizationContinueOptimizationRequest** | [RouteOptimizationContinueOptimizationRequest](RouteOptimizationContinueOptimizationRequest.md) | The settings to continue the optimization with. | |
| **longPollingDuration** | `number` | Optional long-polling duration [s]. When set to a positive value, the request waits up to this many seconds and returns early as soon as the new revision finishes or new intermediate results become available. When omitted or set to 0, the result is returned immediately, before the new revision has had a chance to finish. | [Optional] [Defaults to `0`] |
| **expectedCurrentRevisionId** | `string` | Optional precondition on the current revision of the optimization. When set, the optimization is only continued if the current revision of the optimization is the one identified by this value, and a conflict is returned otherwise. Use it to make sure the optimization is continued from the result the request was based on. The identifier of the current revision is returned by the *listRevisions* operation. When omitted, no precondition is checked. | [Optional] [Defaults to `undefined`] |

### Return type

[**RouteOptimizationOptimizationResult**](RouteOptimizationOptimizationResult.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | A new revision of the optimization has been created and its result is provided. |  -  |
| **0** | Response on failure. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteOptimization

> deleteOptimization(id)



Deletes the optimization. Also stops the optimization if it is currently running. Zstd or Gzip-encoded content is returned in the response if accepted by the client.

### Example

```ts
import {
  Configuration,
  OptimizationApi,
} from '';
import type { DeleteOptimizationRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: apiKeyAuth
    apiKey: "YOUR API KEY",
  });
  const api = new OptimizationApi(config);

  const body = {
    // string | A unique identifier of the optimization.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies DeleteOptimizationRequest;

  try {
    const data = await api.deleteOptimization(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | A unique identifier of the optimization. | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | The optimization has been deleted successfully. |  -  |
| **0** | Response on failure. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getOptimizationProgress

> RouteOptimizationOptimizationProgress getOptimizationProgress(id)



Retrieves the optimization progress. Zstd or Gzip-encoded content is returned in the response if accepted by the client.

### Example

```ts
import {
  Configuration,
  OptimizationApi,
} from '';
import type { GetOptimizationProgressRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: apiKeyAuth
    apiKey: "YOUR API KEY",
  });
  const api = new OptimizationApi(config);

  const body = {
    // string | A unique identifier of the optimization.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies GetOptimizationProgressRequest;

  try {
    const data = await api.getOptimizationProgress(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | A unique identifier of the optimization. | [Defaults to `undefined`] |

### Return type

[**RouteOptimizationOptimizationProgress**](RouteOptimizationOptimizationProgress.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The optimization progress is retrieved successfully. |  -  |
| **0** | Response on failure. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getOptimizationRequest

> RouteOptimizationOptimizationRequest getOptimizationRequest(id, routes)



Retrieves the request for the optimization, optionally with routes from the result included to easily start an optimization from the current state. Zstd or Gzip-encoded content is returned in the response if accepted by the client.

### Example

```ts
import {
  Configuration,
  OptimizationApi,
} from '';
import type { GetOptimizationRequestRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: apiKeyAuth
    apiKey: "YOUR API KEY",
  });
  const api = new OptimizationApi(config);

  const body = {
    // string | A unique identifier of the optimization.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // 'ORIGINAL' | 'FROM_RESULT' | Describes which routes need to be returned in the optimization request. * `ORIGINAL` - The routes from the original request are returned. * `FROM_RESULT` - The routes from the current result are converted to the correct format and returned as part of the request. This is useful to continue optimizing the result. (optional)
    routes: routes_example,
  } satisfies GetOptimizationRequestRequest;

  try {
    const data = await api.getOptimizationRequest(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | A unique identifier of the optimization. | [Defaults to `undefined`] |
| **routes** | `ORIGINAL`, `FROM_RESULT` | Describes which routes need to be returned in the optimization request. * &#x60;ORIGINAL&#x60; - The routes from the original request are returned. * &#x60;FROM_RESULT&#x60; - The routes from the current result are converted to the correct format and returned as part of the request. This is useful to continue optimizing the result. | [Optional] [Defaults to `&#39;ORIGINAL&#39;`] [Enum: ORIGINAL, FROM_RESULT] |

### Return type

[**RouteOptimizationOptimizationRequest**](RouteOptimizationOptimizationRequest.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The request of the optimization. |  -  |
| **0** | Response on failure. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getOptimizationResult

> RouteOptimizationOptimizationResult getOptimizationResult(id, longPollingDuration)



Retrieves the current result of the optimization. While the optimization is running, this will return intermediate metrics to track the progress. Once succeeded, the optimized routes are returned. While a newly created revision of the optimization is still being calculated, the result of the previous revision is returned. Zstd or Gzip-encoded content is returned in the response if accepted by the client.

### Example

```ts
import {
  Configuration,
  OptimizationApi,
} from '';
import type { GetOptimizationResultRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: apiKeyAuth
    apiKey: "YOUR API KEY",
  });
  const api = new OptimizationApi(config);

  const body = {
    // string | A unique identifier of the optimization.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // number | Optional long-polling duration [s]. When set to a positive value, the request waits up to this many seconds and returns early as soon as the optimization finishes or new intermediate results become available. When omitted or set to 0, the current result is returned immediately. (optional)
    longPollingDuration: 56,
  } satisfies GetOptimizationResultRequest;

  try {
    const data = await api.getOptimizationResult(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | A unique identifier of the optimization. | [Defaults to `undefined`] |
| **longPollingDuration** | `number` | Optional long-polling duration [s]. When set to a positive value, the request waits up to this many seconds and returns early as soon as the optimization finishes or new intermediate results become available. When omitted or set to 0, the current result is returned immediately. | [Optional] [Defaults to `0`] |

### Return type

[**RouteOptimizationOptimizationResult**](RouteOptimizationOptimizationResult.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The current result of the optimization is successfully provided. |  -  |
| **0** | Response on failure. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getRevisionRequest

> RouteOptimizationOptimizationRequest getRevisionRequest(id, revisionId, routes)



**This operation is in an experimental state and may change at any time.**  Retrieves the request of the given revision of the optimization, optionally with routes from the result of the revision included to easily start an optimization from its state. Zstd or Gzip-encoded content is returned in the response if accepted by the client.

### Example

```ts
import {
  Configuration,
  OptimizationApi,
} from '';
import type { GetRevisionRequestRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: apiKeyAuth
    apiKey: "YOUR API KEY",
  });
  const api = new OptimizationApi(config);

  const body = {
    // string | A unique identifier of the optimization.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | A unique identifier of the revision of the optimization.
    revisionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // 'ORIGINAL' | 'FROM_RESULT' | Describes which routes need to be returned in the revision request. * `ORIGINAL` - The routes from the original request are returned. * `FROM_RESULT` - The routes from the result of the revision are converted to the correct format and returned as part of the request. This is useful to continue optimizing the result. (optional)
    routes: routes_example,
  } satisfies GetRevisionRequestRequest;

  try {
    const data = await api.getRevisionRequest(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | A unique identifier of the optimization. | [Defaults to `undefined`] |
| **revisionId** | `string` | A unique identifier of the revision of the optimization. | [Defaults to `undefined`] |
| **routes** | `ORIGINAL`, `FROM_RESULT` | Describes which routes need to be returned in the revision request. * &#x60;ORIGINAL&#x60; - The routes from the original request are returned. * &#x60;FROM_RESULT&#x60; - The routes from the result of the revision are converted to the correct format and returned as part of the request. This is useful to continue optimizing the result. | [Optional] [Defaults to `&#39;ORIGINAL&#39;`] [Enum: ORIGINAL, FROM_RESULT] |

### Return type

[**RouteOptimizationOptimizationRequest**](RouteOptimizationOptimizationRequest.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The request of the revision. |  -  |
| **0** | Response on failure. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getRevisionResult

> RouteOptimizationOptimizationResult getRevisionResult(id, revisionId, longPollingDuration)



**This operation is in an experimental state and may change at any time.**  Retrieves the result of the given revision of the optimization. While the revision is being calculated, this will return intermediate metrics to track the progress. Once succeeded, the optimized routes are returned. Zstd or Gzip-encoded content is returned in the response if accepted by the client.

### Example

```ts
import {
  Configuration,
  OptimizationApi,
} from '';
import type { GetRevisionResultRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: apiKeyAuth
    apiKey: "YOUR API KEY",
  });
  const api = new OptimizationApi(config);

  const body = {
    // string | A unique identifier of the optimization.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | A unique identifier of the revision of the optimization.
    revisionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // number | Optional long-polling duration [s]. When set to a positive value, the request waits up to this many seconds and returns early as soon as the revision finishes or new intermediate results become available. When omitted or set to 0, the current result of the revision is returned immediately. (optional)
    longPollingDuration: 56,
  } satisfies GetRevisionResultRequest;

  try {
    const data = await api.getRevisionResult(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | A unique identifier of the optimization. | [Defaults to `undefined`] |
| **revisionId** | `string` | A unique identifier of the revision of the optimization. | [Defaults to `undefined`] |
| **longPollingDuration** | `number` | Optional long-polling duration [s]. When set to a positive value, the request waits up to this many seconds and returns early as soon as the revision finishes or new intermediate results become available. When omitted or set to 0, the current result of the revision is returned immediately. | [Optional] [Defaults to `0`] |

### Return type

[**RouteOptimizationOptimizationResult**](RouteOptimizationOptimizationResult.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The result of the revision is successfully provided. |  -  |
| **0** | Response on failure. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getScheduleOrdersResult

> RouteOptimizationScheduleOrdersResult getScheduleOrdersResult(id, scheduleOrdersId, longPollingDuration)



**This operation is in an experimental state and may change at any time.**  Retrieves the result of a schedule-orders request. While the search is running, the list of options is empty. Once succeeded, each option describes a distinct way to schedule the requested orders, including the routes containing those orders, the resulting violations and metrics, and the identifier of the revision it is stored as. Zstd or Gzip-encoded content is returned in the response if accepted by the client.  Use &#x60;longPollingDuration&#x60; to wait for the search to complete within this same call. If it has not completed by then, the current state of the search is returned with status &#x60;RUNNING&#x60;.

### Example

```ts
import {
  Configuration,
  OptimizationApi,
} from '';
import type { GetScheduleOrdersResultRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: apiKeyAuth
    apiKey: "YOUR API KEY",
  });
  const api = new OptimizationApi(config);

  const body = {
    // string | A unique identifier of the optimization.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | A unique identifier of the schedule-orders request.
    scheduleOrdersId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // number | Optional long-polling duration [s]. When set to a positive value, the request waits up to this many seconds and returns early as soon as the search finishes. When omitted or set to 0, the current result is returned immediately. (optional)
    longPollingDuration: 56,
  } satisfies GetScheduleOrdersResultRequest;

  try {
    const data = await api.getScheduleOrdersResult(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | A unique identifier of the optimization. | [Defaults to `undefined`] |
| **scheduleOrdersId** | `string` | A unique identifier of the schedule-orders request. | [Defaults to `undefined`] |
| **longPollingDuration** | `number` | Optional long-polling duration [s]. When set to a positive value, the request waits up to this many seconds and returns early as soon as the search finishes. When omitted or set to 0, the current result is returned immediately. | [Optional] [Defaults to `0`] |

### Return type

[**RouteOptimizationScheduleOrdersResult**](RouteOptimizationScheduleOrdersResult.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The result of the schedule-orders request is successfully provided. |  -  |
| **0** | Response on failure. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listOptimizations

> RouteOptimizationOptimizationSummaries listOptimizations(cursor, limit, createdBefore, createdAfter, deletionBefore, deletionAfter, name, tags, statuses, optimizationIds)



Retrieves a list of optimization summaries that match the specified search criteria. Zstd or Gzip-encoded content is returned in the response if accepted by the client.

### Example

```ts
import {
  Configuration,
  OptimizationApi,
} from '';
import type { ListOptimizationsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: apiKeyAuth
    apiKey: "YOUR API KEY",
  });
  const api = new OptimizationApi(config);

  const body = {
    // string | A pagination cursor for retrieving the next page of results. Use the `nextCursor` value from a previous response to fetch subsequent pages. Omit this parameter to retrieve the first page of optimizations. (optional)
    cursor: cursor_example,
    // number | Maximum number of optimizations to return per page. If more results exist, the response includes a `nextCursor` value for pagination. Use this cursor in subsequent requests to retrieve additional pages. (optional)
    limit: 56,
    // Date | Filter optimizations created before this date and time. Formatted according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339#section-5.6). (optional)
    createdBefore: 2023-10-03T12:00Z,
    // Date | Filter optimizations created after this date and time. Formatted according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339#section-5.6). (optional)
    createdAfter: 2023-10-03T12:00Z,
    // Date | Filter optimizations which are to be deleted before this date and time. Formatted according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339#section-5.6). (optional)
    deletionBefore: 2023-10-03T12:00Z,
    // Date | Filter optimizations which are to be deleted after this date and time. Formatted according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339#section-5.6). (optional)
    deletionAfter: 2023-10-03T12:00Z,
    // string | Filter optimizations containing this name. Allows printable ASCII characters and most Unicode characters (excluding control characters and certain reserved ranges). (optional)
    name: name_example,
    // Array<string> | Filter optimizations containing all of these tags. (optional)
    tags: ...,
    // Array<RouteOptimizationOptimizationStatus> | Filter optimizations having any of these statuses. (optional)
    statuses: ...,
    // Array<string> | Filter optimizations having any of these ids. (optional)
    optimizationIds: ...,
  } satisfies ListOptimizationsRequest;

  try {
    const data = await api.listOptimizations(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **cursor** | `string` | A pagination cursor for retrieving the next page of results. Use the &#x60;nextCursor&#x60; value from a previous response to fetch subsequent pages. Omit this parameter to retrieve the first page of optimizations. | [Optional] [Defaults to `undefined`] |
| **limit** | `number` | Maximum number of optimizations to return per page. If more results exist, the response includes a &#x60;nextCursor&#x60; value for pagination. Use this cursor in subsequent requests to retrieve additional pages. | [Optional] [Defaults to `50`] |
| **createdBefore** | `Date` | Filter optimizations created before this date and time. Formatted according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339#section-5.6). | [Optional] [Defaults to `undefined`] |
| **createdAfter** | `Date` | Filter optimizations created after this date and time. Formatted according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339#section-5.6). | [Optional] [Defaults to `undefined`] |
| **deletionBefore** | `Date` | Filter optimizations which are to be deleted before this date and time. Formatted according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339#section-5.6). | [Optional] [Defaults to `undefined`] |
| **deletionAfter** | `Date` | Filter optimizations which are to be deleted after this date and time. Formatted according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339#section-5.6). | [Optional] [Defaults to `undefined`] |
| **name** | `string` | Filter optimizations containing this name. Allows printable ASCII characters and most Unicode characters (excluding control characters and certain reserved ranges). | [Optional] [Defaults to `undefined`] |
| **tags** | `Array<string>` | Filter optimizations containing all of these tags. | [Optional] |
| **statuses** | `Array<RouteOptimizationOptimizationStatus>` | Filter optimizations having any of these statuses. | [Optional] |
| **optimizationIds** | `Array<string>` | Filter optimizations having any of these ids. | [Optional] |

### Return type

[**RouteOptimizationOptimizationSummaries**](RouteOptimizationOptimizationSummaries.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Optimization summaries retrieved successfully. |  -  |
| **0** | Response on failure. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## listRevisions

> RouteOptimizationRevisionSummaries listRevisions(id, cursor, limit, createdBefore, createdAfter, revisionIds)



**This operation is in an experimental state and may change at any time.**  Retrieves the revisions of an optimization that match the specified search criteria, along with the current revision of the optimization. Only revisions that have been the current revision of the optimization at some point are listed, so a revision produced by the *scheduleOrders* endpoint appears once it has been applied. Zstd or Gzip-encoded content is returned in the response if accepted by the client.

### Example

```ts
import {
  Configuration,
  OptimizationApi,
} from '';
import type { ListRevisionsRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: apiKeyAuth
    apiKey: "YOUR API KEY",
  });
  const api = new OptimizationApi(config);

  const body = {
    // string | A unique identifier of the optimization.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // string | A pagination cursor for retrieving the next page of results. Use the `nextCursor` value from a previous response to fetch subsequent pages. Omit this parameter to retrieve the first page of revisions. (optional)
    cursor: cursor_example,
    // number | Maximum number of revisions to return per page. If more results exist, the response includes a `nextCursor` value for pagination. Use this cursor in subsequent requests to retrieve additional pages. (optional)
    limit: 56,
    // Date | Filter revisions created before this date and time. Formatted according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339#section-5.6). (optional)
    createdBefore: 2023-10-03T12:00Z,
    // Date | Filter revisions created after this date and time. Formatted according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339#section-5.6). (optional)
    createdAfter: 2023-10-03T12:00Z,
    // Array<string> | Filter revisions having any of these ids. An empty list does not filter the revisions. (optional)
    revisionIds: ...,
  } satisfies ListRevisionsRequest;

  try {
    const data = await api.listRevisions(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | A unique identifier of the optimization. | [Defaults to `undefined`] |
| **cursor** | `string` | A pagination cursor for retrieving the next page of results. Use the &#x60;nextCursor&#x60; value from a previous response to fetch subsequent pages. Omit this parameter to retrieve the first page of revisions. | [Optional] [Defaults to `undefined`] |
| **limit** | `number` | Maximum number of revisions to return per page. If more results exist, the response includes a &#x60;nextCursor&#x60; value for pagination. Use this cursor in subsequent requests to retrieve additional pages. | [Optional] [Defaults to `50`] |
| **createdBefore** | `Date` | Filter revisions created before this date and time. Formatted according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339#section-5.6). | [Optional] [Defaults to `undefined`] |
| **createdAfter** | `Date` | Filter revisions created after this date and time. Formatted according to [RFC 3339, section 5.6](https://tools.ietf.org/html/rfc3339#section-5.6). | [Optional] [Defaults to `undefined`] |
| **revisionIds** | `Array<string>` | Filter revisions having any of these ids. An empty list does not filter the revisions. | [Optional] |

### Return type

[**RouteOptimizationRevisionSummaries**](RouteOptimizationRevisionSummaries.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Revision summaries retrieved successfully. |  -  |
| **0** | Response on failure. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## scheduleOrders

> RouteOptimizationScheduleOrdersResult scheduleOrders(id, routeOptimizationScheduleOrdersRequest, longPollingDuration, expectedCurrentRevisionId)



**This operation is in an experimental state and may change at any time.**  Explores ways to schedule a set of orders into the routes of the current result of an optimization without re-optimizing all of those routes. The current revision of the optimization must have succeeded, or failed unless it is a failed change of the optimization request. A failed current revision is planned from the request and result it started from. Orders that are currently unscheduled are added to a route, while orders that are already scheduled are moved. In contrast to an optimization, this search also considers options that violate constraints. Each option is stored as a revision of the optimization, which becomes the current result once that option is applied. Zstd or Gzip-encoded content is supported in the request body and returned in the response if accepted by the client.  The search runs asynchronously, but the response already carries its result: use &#x60;longPollingDuration&#x60; to wait for the search to complete within this same call. If it has not completed by then, the result is returned with status &#x60;RUNNING&#x60; and the remaining options can be retrieved from the *getScheduleOrdersResult* endpoint using the returned &#x60;id&#x60;.  A limited number of schedule-orders searches may run in parallel for the same optimization; a request beyond that limit is rejected with a conflict. A schedule-orders search is also rejected with a conflict while a mutating edit that changes the optimization\&#39;s revision (such as *unscheduleOrders*) is still in progress.  Use &#x60;expectedCurrentRevisionId&#x60; to make this call conditional on the current revision of the optimization, so it fails with a conflict instead of exploring options from a result the request was not based on.

### Example

```ts
import {
  Configuration,
  OptimizationApi,
} from '';
import type { ScheduleOrdersRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: apiKeyAuth
    apiKey: "YOUR API KEY",
  });
  const api = new OptimizationApi(config);

  const body = {
    // string | A unique identifier of the optimization.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // RouteOptimizationScheduleOrdersRequest | The orders to schedule together with the settings, positions and grouping constraints to consider.
    routeOptimizationScheduleOrdersRequest: ...,
    // number | Optional long-polling duration [s]. When set to a positive value, the request waits up to this many seconds and returns early as soon as the search finishes. When omitted or set to 0, the result is returned immediately, before the search has had a chance to finish. (optional)
    longPollingDuration: 56,
    // string | Optional precondition on the current revision of the optimization. When set, the search is only started if the current revision of the optimization is the one identified by this value, and a conflict is returned otherwise. Use it to make sure the options are explored from the result the request was based on. The identifier of the current revision is returned by the *listRevisions* operation. When omitted, no precondition is checked. (optional)
    expectedCurrentRevisionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies ScheduleOrdersRequest;

  try {
    const data = await api.scheduleOrders(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | A unique identifier of the optimization. | [Defaults to `undefined`] |
| **routeOptimizationScheduleOrdersRequest** | [RouteOptimizationScheduleOrdersRequest](RouteOptimizationScheduleOrdersRequest.md) | The orders to schedule together with the settings, positions and grouping constraints to consider. | |
| **longPollingDuration** | `number` | Optional long-polling duration [s]. When set to a positive value, the request waits up to this many seconds and returns early as soon as the search finishes. When omitted or set to 0, the result is returned immediately, before the search has had a chance to finish. | [Optional] [Defaults to `0`] |
| **expectedCurrentRevisionId** | `string` | Optional precondition on the current revision of the optimization. When set, the search is only started if the current revision of the optimization is the one identified by this value, and a conflict is returned otherwise. Use it to make sure the options are explored from the result the request was based on. The identifier of the current revision is returned by the *listRevisions* operation. When omitted, no precondition is checked. | [Optional] [Defaults to `undefined`] |

### Return type

[**RouteOptimizationScheduleOrdersResult**](RouteOptimizationScheduleOrdersResult.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The schedule-orders request has been accepted and its result is provided. |  -  |
| **0** | Response on failure. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## setCurrentRevision

> RouteOptimizationOptimizationResult setCurrentRevision(id, routeOptimizationSetCurrentRevisionRequest, longPollingDuration, expectedCurrentRevisionId)



**This operation is in an experimental state and may change at any time.**  Sets the current revision of the optimization to an existing revision. The referenced revision becomes the current one and its result is returned. The revision must belong to the given optimization. The current revision of the optimization must have succeeded or failed when making this call, otherwise a conflict is returned. A conflict is also returned while an edit that changes the optimization\&#39;s revision (such as *unscheduleOrders*) is still in progress. The revision that is set may still be running. Use this endpoint to apply an option found by the *scheduleOrders* endpoint. Zstd or Gzip-encoded content is supported in the request body and returned in the response if accepted by the client.  When the revision that is set is still running, use &#x60;longPollingDuration&#x60; to wait for it to complete within this same call. If it has not completed by then, the current state of that revision is returned.  Use &#x60;expectedCurrentRevisionId&#x60; to make this call conditional on the current revision of the optimization, so it fails with a conflict instead of discarding a revision that another request made current in the meantime.

### Example

```ts
import {
  Configuration,
  OptimizationApi,
} from '';
import type { SetCurrentRevisionRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: apiKeyAuth
    apiKey: "YOUR API KEY",
  });
  const api = new OptimizationApi(config);

  const body = {
    // string | A unique identifier of the optimization.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // RouteOptimizationSetCurrentRevisionRequest | The revision that should become the current one.
    routeOptimizationSetCurrentRevisionRequest: ...,
    // number | Optional long-polling duration [s]. When set to a positive value, the request waits up to this many seconds and returns early as soon as the revision that is set finishes or new intermediate results become available. When omitted or set to 0, the result is returned immediately, even when that revision is still running. (optional)
    longPollingDuration: 56,
    // string | Optional precondition on the current revision of the optimization. When set, the current revision is only changed if it is the one identified by this value, and a conflict is returned otherwise. Use it to avoid discarding a revision that another request made current in the meantime. The identifier of the current revision is returned by the *listRevisions* operation. When omitted, no precondition is checked. (optional)
    expectedCurrentRevisionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies SetCurrentRevisionRequest;

  try {
    const data = await api.setCurrentRevision(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | A unique identifier of the optimization. | [Defaults to `undefined`] |
| **routeOptimizationSetCurrentRevisionRequest** | [RouteOptimizationSetCurrentRevisionRequest](RouteOptimizationSetCurrentRevisionRequest.md) | The revision that should become the current one. | |
| **longPollingDuration** | `number` | Optional long-polling duration [s]. When set to a positive value, the request waits up to this many seconds and returns early as soon as the revision that is set finishes or new intermediate results become available. When omitted or set to 0, the result is returned immediately, even when that revision is still running. | [Optional] [Defaults to `0`] |
| **expectedCurrentRevisionId** | `string` | Optional precondition on the current revision of the optimization. When set, the current revision is only changed if it is the one identified by this value, and a conflict is returned otherwise. Use it to avoid discarding a revision that another request made current in the meantime. The identifier of the current revision is returned by the *listRevisions* operation. When omitted, no precondition is checked. | [Optional] [Defaults to `undefined`] |

### Return type

[**RouteOptimizationOptimizationResult**](RouteOptimizationOptimizationResult.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | The current revision has been updated and its result is provided. |  -  |
| **0** | Response on failure. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## startOptimization

> RouteOptimizationOptimizationIdentifier startOptimization(routeOptimizationOptimizationRequest)



Initiates a cost-minimizing optimization that efficiently schedules orders onto routes. The routes are assigned to the provided vehicles and/or resources and satisfy the given constraints. Once the optimization is accepted, the optimization starts for the requested duration after which the resulting routes can be retrieved. Zstd or Gzip-encoded content is supported in the request body and returned in the response if accepted by the client.

### Example

```ts
import {
  Configuration,
  OptimizationApi,
} from '';
import type { StartOptimizationRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: apiKeyAuth
    apiKey: "YOUR API KEY",
  });
  const api = new OptimizationApi(config);

  const body = {
    // RouteOptimizationOptimizationRequest | The data needed to optimize the routes.
    routeOptimizationOptimizationRequest: ...,
  } satisfies StartOptimizationRequest;

  try {
    const data = await api.startOptimization(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **routeOptimizationOptimizationRequest** | [RouteOptimizationOptimizationRequest](RouteOptimizationOptimizationRequest.md) | The data needed to optimize the routes. | |

### Return type

[**RouteOptimizationOptimizationIdentifier**](RouteOptimizationOptimizationIdentifier.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | The request has been accepted for optimization. |  -  |
| **0** | Response on failure. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## stopOptimization

> stopOptimization(id)



Stops an optimization. Once accepted, the optimization will stop as soon as possible and the final state of the routes can be retrieved. Zstd or Gzip-encoded content is returned in the response if accepted by the client.

### Example

```ts
import {
  Configuration,
  OptimizationApi,
} from '';
import type { StopOptimizationRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: apiKeyAuth
    apiKey: "YOUR API KEY",
  });
  const api = new OptimizationApi(config);

  const body = {
    // string | A unique identifier of the optimization.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies StopOptimizationRequest;

  try {
    const data = await api.stopOptimization(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | A unique identifier of the optimization. | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **202** | Stopping the optimization is successfully triggered. |  -  |
| **0** | Response on failure. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## unscheduleOrders

> RouteOptimizationOptimizationResult unscheduleOrders(id, routeOptimizationUnscheduleOrdersRequest, longPollingDuration, expectedCurrentRevisionId)



**This operation is in an experimental state and may change at any time.**  Unschedules the specified orders from the current result of an optimization. The current revision of the optimization must have succeeded, or failed unless it is a failed change of the optimization request. A failed current revision is planned from the request and result it started from. This creates a new revision of the optimization in which the given orders are no longer scheduled, while the remaining routes are preserved. The new revision automatically becomes the current one. Zstd or Gzip-encoded content is supported in the request body and returned in the response if accepted by the client.  The new revision is calculated asynchronously, but the response already carries the result of the optimization: use &#x60;longPollingDuration&#x60; to wait for that revision to complete within this same call. The same result can be retrieved again at any time from the *getOptimizationResult* endpoint.  This edit requires exclusive access to the optimization: it is rejected with a conflict while any other edit of the same optimization is still in progress, and while it is in progress any other edit of that optimization (such as *scheduleOrders*) is likewise rejected with a conflict.  Use &#x60;expectedCurrentRevisionId&#x60; to make this call conditional on the current revision of the optimization, so it fails with a conflict instead of unscheduling the orders from a result the request was not based on.

### Example

```ts
import {
  Configuration,
  OptimizationApi,
} from '';
import type { UnscheduleOrdersRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: apiKeyAuth
    apiKey: "YOUR API KEY",
  });
  const api = new OptimizationApi(config);

  const body = {
    // string | A unique identifier of the optimization.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // RouteOptimizationUnscheduleOrdersRequest | The orders that should be unscheduled.
    routeOptimizationUnscheduleOrdersRequest: ...,
    // number | Optional long-polling duration [s]. When set to a positive value, the request waits up to this many seconds and returns early as soon as the new revision finishes or new intermediate results become available. When omitted or set to 0, the result is returned immediately, before the new revision has had a chance to finish. (optional)
    longPollingDuration: 56,
    // string | Optional precondition on the current revision of the optimization. When set, the new revision is only created if the current revision of the optimization is the one identified by this value, and a conflict is returned otherwise. Use it to make sure the orders are unscheduled from the result the request was based on. The identifier of the current revision is returned by the *listRevisions* operation. When omitted, no precondition is checked. (optional)
    expectedCurrentRevisionId: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
  } satisfies UnscheduleOrdersRequest;

  try {
    const data = await api.unscheduleOrders(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | A unique identifier of the optimization. | [Defaults to `undefined`] |
| **routeOptimizationUnscheduleOrdersRequest** | [RouteOptimizationUnscheduleOrdersRequest](RouteOptimizationUnscheduleOrdersRequest.md) | The orders that should be unscheduled. | |
| **longPollingDuration** | `number` | Optional long-polling duration [s]. When set to a positive value, the request waits up to this many seconds and returns early as soon as the new revision finishes or new intermediate results become available. When omitted or set to 0, the result is returned immediately, before the new revision has had a chance to finish. | [Optional] [Defaults to `0`] |
| **expectedCurrentRevisionId** | `string` | Optional precondition on the current revision of the optimization. When set, the new revision is only created if the current revision of the optimization is the one identified by this value, and a conflict is returned otherwise. Use it to make sure the orders are unscheduled from the result the request was based on. The identifier of the current revision is returned by the *listRevisions* operation. When omitted, no precondition is checked. | [Optional] [Defaults to `undefined`] |

### Return type

[**RouteOptimizationOptimizationResult**](RouteOptimizationOptimizationResult.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | A new revision of the optimization has been created with the requested orders unscheduled and its result is provided. |  -  |
| **0** | Response on failure. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateOptimizationMetadata

> updateOptimizationMetadata(id, routeOptimizationUpdateMetadataRequest)



Updates the metadata of an optimization.

### Example

```ts
import {
  Configuration,
  OptimizationApi,
} from '';
import type { UpdateOptimizationMetadataRequest } from '';

async function example() {
  console.log("🚀 Testing  SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: apiKeyAuth
    apiKey: "YOUR API KEY",
  });
  const api = new OptimizationApi(config);

  const body = {
    // string | A unique identifier of the optimization.
    id: 38400000-8cf0-11bd-b23e-10b96e4ef00d,
    // RouteOptimizationUpdateMetadataRequest | The metadata to update for an optimization.
    routeOptimizationUpdateMetadataRequest: ...,
  } satisfies UpdateOptimizationMetadataRequest;

  try {
    const data = await api.updateOptimizationMetadata(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` | A unique identifier of the optimization. | [Defaults to `undefined`] |
| **routeOptimizationUpdateMetadataRequest** | [RouteOptimizationUpdateMetadataRequest](RouteOptimizationUpdateMetadataRequest.md) | The metadata to update for an optimization. | |

### Return type

`void` (Empty response body)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Update is successfully executed. |  -  |
| **0** | Response on failure. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

