
# RouteOptimizationScheduleOrdersPosition

A position at which the requested tasks may be scheduled. A position pins the tasks to a specific route, restricts them to a part of an existing route, or both. At least one of `vehicleId`, `shiftId`, `after` or `before` must be provided. `vehicleId` and `shiftId` must not both be provided.

## Properties

Name | Type
------------ | -------------
`vehicleId` | string
`shiftId` | string
`after` | [RouteOptimizationTaskReference](RouteOptimizationTaskReference.md)
`before` | [RouteOptimizationTaskReference](RouteOptimizationTaskReference.md)

## Example

```typescript
import type { RouteOptimizationScheduleOrdersPosition } from ''

// TODO: Update the object below with actual values
const example = {
  "vehicleId": VEHICLE-123,
  "shiftId": MONDAY-EARLY,
  "after": null,
  "before": null,
} satisfies RouteOptimizationScheduleOrdersPosition

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationScheduleOrdersPosition
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


