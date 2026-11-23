
# RouteOptimizationDepotLoadCosts

Defines the costs for loading and unloading orders at the depot based on load dimensions.

## Properties

Name | Type
------------ | -------------
`inbound` | [Array&lt;RouteOptimizationDepotLoadCost&gt;](RouteOptimizationDepotLoadCost.md)
`outbound` | [Array&lt;RouteOptimizationDepotLoadCost&gt;](RouteOptimizationDepotLoadCost.md)

## Example

```typescript
import type { RouteOptimizationDepotLoadCosts } from ''

// TODO: Update the object below with actual values
const example = {
  "inbound": null,
  "outbound": null,
} satisfies RouteOptimizationDepotLoadCosts

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationDepotLoadCosts
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


