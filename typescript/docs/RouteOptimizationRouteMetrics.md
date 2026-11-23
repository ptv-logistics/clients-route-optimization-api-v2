
# RouteOptimizationRouteMetrics

Metrics providing insights into the route.

## Properties

Name | Type
------------ | -------------
`numberOfStops` | number
`numberOfOrders` | number
`cost` | number
`costs` | [RouteOptimizationRouteCosts](RouteOptimizationRouteCosts.md)
`distance` | number
`duration` | number
`durations` | [RouteOptimizationRouteDurations](RouteOptimizationRouteDurations.md)
`vehicleUtilization` | [RouteOptimizationVehicleUtilization](RouteOptimizationVehicleUtilization.md)

## Example

```typescript
import type { RouteOptimizationRouteMetrics } from ''

// TODO: Update the object below with actual values
const example = {
  "numberOfStops": 8,
  "numberOfOrders": 8,
  "cost": 235.23,
  "costs": null,
  "distance": 123456,
  "duration": 25973,
  "durations": null,
  "vehicleUtilization": null,
} satisfies RouteOptimizationRouteMetrics

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationRouteMetrics
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


