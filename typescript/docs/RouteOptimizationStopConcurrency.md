
# RouteOptimizationStopConcurrency

If stop concurrency is specified, each stop at the location must be assigned to a vehicle slot. Two stops may be assigned to the same vehicle slot if the duration between the end of the last appointment of the first stop and the start of the first appointment of the other stop is at least the specified minimum buffer duration, in which case they are not considered concurrent stops. Assigning at least one stop to a slot incurs a cost, encouraging reduction of the maximum number of concurrent stops at the location. If there is no minimum buffer duration, stops where the first appointment starts at the same time as the last ends do not need to be assigned to a vehicle slot. When omitted, stops at this location will not be assigned to a vehicle slot.

## Properties

Name | Type
------------ | -------------
`vehicleSlots` | [Array&lt;RouteOptimizationVehicleSlot&gt;](RouteOptimizationVehicleSlot.md)
`violationCostPerExtraSlot` | number
`minimumBufferDuration` | number

## Example

```typescript
import type { RouteOptimizationStopConcurrency } from ''

// TODO: Update the object below with actual values
const example = {
  "vehicleSlots": null,
  "violationCostPerExtraSlot": 250,
  "minimumBufferDuration": 1800,
} satisfies RouteOptimizationStopConcurrency

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationStopConcurrency
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


