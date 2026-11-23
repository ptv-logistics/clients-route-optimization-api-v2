
# RouteOptimizationOptimizationRequest

The request data needed to start an optimization.

## Properties

Name | Type
------------ | -------------
`settings` | [RouteOptimizationOptimizationSettings](RouteOptimizationOptimizationSettings.md)
`locations` | [Array&lt;RouteOptimizationLocation&gt;](RouteOptimizationLocation.md)
`orders` | [RouteOptimizationOrders](RouteOptimizationOrders.md)
`vehicles` | [Array&lt;RouteOptimizationVehicle&gt;](RouteOptimizationVehicle.md)
`resources` | [Array&lt;RouteOptimizationResource&gt;](RouteOptimizationResource.md)
`depots` | [Array&lt;RouteOptimizationDepot&gt;](RouteOptimizationDepot.md)
`routes` | [Array&lt;RouteOptimizationRouteStructure&gt;](RouteOptimizationRouteStructure.md)
`constraints` | [RouteOptimizationConstraints](RouteOptimizationConstraints.md)
`rules` | [RouteOptimizationRules](RouteOptimizationRules.md)
`metadata` | [RouteOptimizationOptimizationRequestMetadata](RouteOptimizationOptimizationRequestMetadata.md)

## Example

```typescript
import type { RouteOptimizationOptimizationRequest } from ''

// TODO: Update the object below with actual values
const example = {
  "settings": null,
  "locations": null,
  "orders": null,
  "vehicles": null,
  "resources": null,
  "depots": null,
  "routes": null,
  "constraints": null,
  "rules": null,
  "metadata": null,
} satisfies RouteOptimizationOptimizationRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOptimizationRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


