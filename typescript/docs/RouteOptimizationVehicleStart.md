
# RouteOptimizationVehicleStart

Describes the start of a route assigned to the vehicle.

## Properties

Name | Type
------------ | -------------
`locationId` | string
`earliestStartTime` | Date
`latestStartTime` | Date
`duration` | number
`loadedOrders` | [Array&lt;RouteOptimizationLoadedOrder&gt;](RouteOptimizationLoadedOrder.md)

## Example

```typescript
import type { RouteOptimizationVehicleStart } from ''

// TODO: Update the object below with actual values
const example = {
  "locationId": GHENT,
  "earliestStartTime": 2023-10-03T08:00Z,
  "latestStartTime": 2023-10-03T09:00Z,
  "duration": 1800,
  "loadedOrders": null,
} satisfies RouteOptimizationVehicleStart

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationVehicleStart
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


