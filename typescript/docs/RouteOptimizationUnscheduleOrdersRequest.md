
# RouteOptimizationUnscheduleOrdersRequest

Describes which orders should be unscheduled from the current result of the optimization. All tasks belonging to the referenced orders are removed from their routes.

## Properties

Name | Type
------------ | -------------
`description` | string
`orderIds` | Set&lt;string&gt;

## Example

```typescript
import type { RouteOptimizationUnscheduleOrdersRequest } from ''

// TODO: Update the object below with actual values
const example = {
  "description": Customer cancelled,
  "orderIds": null,
} satisfies RouteOptimizationUnscheduleOrdersRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationUnscheduleOrdersRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


