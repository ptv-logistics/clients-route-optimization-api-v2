
# RouteOptimizationStopProperties

Specifies the necessary information needed to schedule a stop at this location. This information is not relevant when the location is the start or end location of a vehicle.

## Properties

Name | Type
------------ | -------------
`preparationDuration` | number
`timeSlots` | [Array&lt;RouteOptimizationTimeSlot&gt;](RouteOptimizationTimeSlot.md)
`taskAggregation` | [RouteOptimizationStopTaskAggregation](RouteOptimizationStopTaskAggregation.md)
`concurrency` | [RouteOptimizationStopConcurrency](RouteOptimizationStopConcurrency.md)

## Example

```typescript
import type { RouteOptimizationStopProperties } from ''

// TODO: Update the object below with actual values
const example = {
  "preparationDuration": 900,
  "timeSlots": null,
  "taskAggregation": null,
  "concurrency": null,
} satisfies RouteOptimizationStopProperties

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationStopProperties
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


