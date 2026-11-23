
# RouteOptimizationScheduleOrdersStatus

Describes the current status of a schedule-orders request. * `RUNNING` - The request is being processed. The list of options may be empty or incomplete. * `FAILED` - The request has failed. An error will be provided to clarify what went wrong. * `SUCCEEDED` - The request has completed successfully and all options are available.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { RouteOptimizationScheduleOrdersStatus } from ''

// TODO: Update the object below with actual values
const example = {
} satisfies RouteOptimizationScheduleOrdersStatus

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationScheduleOrdersStatus
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


