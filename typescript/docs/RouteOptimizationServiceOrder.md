
# RouteOptimizationServiceOrder

A request to provide a service at a specific location.

## Properties

Name | Type
------------ | -------------
`id` | string
`task` | [RouteOptimizationTaskProperties](RouteOptimizationTaskProperties.md)
`properties` | [RouteOptimizationServiceOrderProperties](RouteOptimizationServiceOrderProperties.md)

## Example

```typescript
import type { RouteOptimizationServiceOrder } from ''

// TODO: Update the object below with actual values
const example = {
  "id": ELEVATOR_MAINTENANCE-123,
  "task": null,
  "properties": null,
} satisfies RouteOptimizationServiceOrder

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationServiceOrder
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


