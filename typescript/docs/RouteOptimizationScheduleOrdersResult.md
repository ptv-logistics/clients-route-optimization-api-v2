
# RouteOptimizationScheduleOrdersResult

The result of a schedule-orders request.

## Properties

Name | Type
------------ | -------------
`id` | string
`status` | [RouteOptimizationScheduleOrdersStatus](RouteOptimizationScheduleOrdersStatus.md)
`options` | [Array&lt;RouteOptimizationScheduleOrdersOption&gt;](RouteOptimizationScheduleOrdersOption.md)
`error` | Error

## Example

```typescript
import type { RouteOptimizationScheduleOrdersResult } from ''

// TODO: Update the object below with actual values
const example = {
  "id": acde070d-8c4c-4f0d-9d8a-162843c10333,
  "status": null,
  "options": null,
  "error": null,
} satisfies RouteOptimizationScheduleOrdersResult

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationScheduleOrdersResult
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


