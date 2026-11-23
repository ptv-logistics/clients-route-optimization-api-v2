
# RouteOptimizationVehicleUtilization

Indicates how much the vehicle constraints affect route optimization potential.

## Properties

Name | Type
------------ | -------------
`duration` | number
`drivingDuration` | number
`distance` | number
`stops` | number
`load` | number

## Example

```typescript
import type { RouteOptimizationVehicleUtilization } from ''

// TODO: Update the object below with actual values
const example = {
  "duration": null,
  "drivingDuration": null,
  "distance": null,
  "stops": null,
  "load": null,
} satisfies RouteOptimizationVehicleUtilization

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationVehicleUtilization
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


