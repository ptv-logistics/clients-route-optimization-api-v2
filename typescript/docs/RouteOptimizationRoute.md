
# RouteOptimizationRoute

A route is a sequence of tasks assigned to a vehicle.

## Properties

Name | Type
------------ | -------------
`vehicleId` | string
`resources` | [Array&lt;RouteOptimizationRouteResource&gt;](RouteOptimizationRouteResource.md)
`resourceIds` | Set&lt;string&gt;
`start` | [RouteOptimizationRouteStart](RouteOptimizationRouteStart.md)
`stops` | [Array&lt;RouteOptimizationStop&gt;](RouteOptimizationStop.md)
`end` | [RouteOptimizationRouteEnd](RouteOptimizationRouteEnd.md)
`metrics` | [RouteOptimizationRouteMetrics](RouteOptimizationRouteMetrics.md)

## Example

```typescript
import type { RouteOptimizationRoute } from ''

// TODO: Update the object below with actual values
const example = {
  "vehicleId": VEHICLE-123,
  "resources": null,
  "resourceIds": null,
  "start": null,
  "stops": null,
  "end": null,
  "metrics": null,
} satisfies RouteOptimizationRoute

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationRoute
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


