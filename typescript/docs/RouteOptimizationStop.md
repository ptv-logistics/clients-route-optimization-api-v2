
# RouteOptimizationStop

A location visit on a route where one or more tasks are scheduled.

## Properties

Name | Type
------------ | -------------
`locationId` | string
`approach` | [RouteOptimizationLeg](RouteOptimizationLeg.md)
`arrival` | Date
`preparationDuration` | number
`appointments` | [Array&lt;RouteOptimizationAppointment&gt;](RouteOptimizationAppointment.md)
`charging` | [Array&lt;RouteOptimizationCharging&gt;](RouteOptimizationCharging.md)
`breaks` | [Array&lt;RouteOptimizationBreak&gt;](RouteOptimizationBreak.md)
`vehicleSlotIndex` | number
`departure` | Date

## Example

```typescript
import type { RouteOptimizationStop } from ''

// TODO: Update the object below with actual values
const example = {
  "locationId": LOCATION-123,
  "approach": null,
  "arrival": 2023-10-03T12:30Z,
  "preparationDuration": 600,
  "appointments": null,
  "charging": null,
  "breaks": null,
  "vehicleSlotIndex": 1,
  "departure": 2023-10-03T14:00Z,
} satisfies RouteOptimizationStop

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationStop
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


