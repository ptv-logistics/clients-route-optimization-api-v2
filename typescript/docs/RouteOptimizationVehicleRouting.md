
# RouteOptimizationVehicleRouting

Specifies how time-distance data must be calculated for routes driven by the vehicle.

## Properties

Name | Type
------------ | -------------
`profile` | string
`speedFactor` | number
`violations` | [RouteOptimizationRoutingViolationStrategy](RouteOptimizationRoutingViolationStrategy.md)
`trafficMode` | [RouteOptimizationTrafficMode](RouteOptimizationTrafficMode.md)

## Example

```typescript
import type { RouteOptimizationVehicleRouting } from ''

// TODO: Update the object below with actual values
const example = {
  "profile": EUR_VAN,
  "speedFactor": 1.1,
  "violations": null,
  "trafficMode": null,
} satisfies RouteOptimizationVehicleRouting

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationVehicleRouting
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


