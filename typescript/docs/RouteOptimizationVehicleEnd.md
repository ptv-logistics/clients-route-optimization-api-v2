
# RouteOptimizationVehicleEnd

Describes the end of a route assigned to the vehicle.

## Properties

Name | Type
------------ | -------------
`locationId` | string
`latestEndTime` | Date
`duration` | number

## Example

```typescript
import type { RouteOptimizationVehicleEnd } from ''

// TODO: Update the object below with actual values
const example = {
  "locationId": BRUSSELS,
  "latestEndTime": 2023-10-03T16:00Z,
  "duration": 1800,
} satisfies RouteOptimizationVehicleEnd

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationVehicleEnd
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


