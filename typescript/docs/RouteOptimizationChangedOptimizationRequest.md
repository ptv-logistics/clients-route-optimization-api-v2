
# RouteOptimizationChangedOptimizationRequest

The changed planning data of an optimization. It replaces the planning data of the optimization completely, so everything that should remain unchanged has to be provided again. The routes are not part of it. The new revision starts from the routes of the current result of the optimization, which are reconstructed against the changed request. The settings are not part of it either, since the routes are not optimized any further. They remain unchanged, as does the metadata, which can be changed through the *updateOptimizationMetadata* endpoint.

## Properties

Name | Type
------------ | -------------
`description` | string
`locations` | [Array&lt;RouteOptimizationLocation&gt;](RouteOptimizationLocation.md)
`orders` | [RouteOptimizationOrders](RouteOptimizationOrders.md)
`vehicles` | [Array&lt;RouteOptimizationVehicle&gt;](RouteOptimizationVehicle.md)
`resources` | [Array&lt;RouteOptimizationResource&gt;](RouteOptimizationResource.md)
`depots` | [Array&lt;RouteOptimizationDepot&gt;](RouteOptimizationDepot.md)
`constraints` | [RouteOptimizationConstraints](RouteOptimizationConstraints.md)
`rules` | [RouteOptimizationRules](RouteOptimizationRules.md)

## Example

```typescript
import type { RouteOptimizationChangedOptimizationRequest } from ''

// TODO: Update the object below with actual values
const example = {
  "description": Cancelled customer order,
  "locations": null,
  "orders": null,
  "vehicles": null,
  "resources": null,
  "depots": null,
  "constraints": null,
  "rules": null,
} satisfies RouteOptimizationChangedOptimizationRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationChangedOptimizationRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


