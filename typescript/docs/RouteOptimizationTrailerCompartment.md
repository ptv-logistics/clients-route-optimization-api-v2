
# RouteOptimizationTrailerCompartment

Defines a trailer compartment available for loading orders.

## Properties

Name | Type
------------ | -------------
`id` | string
`maximumLoads` | [Array&lt;RouteOptimizationLoad&gt;](RouteOptimizationLoad.md)
`loadingStrategy` | [RouteOptimizationCompartmentLoadingStrategy](RouteOptimizationCompartmentLoadingStrategy.md)
`loadedOrderIds` | Array&lt;string&gt;
`categories` | Array&lt;string&gt;

## Example

```typescript
import type { RouteOptimizationTrailerCompartment } from ''

// TODO: Update the object below with actual values
const example = {
  "id": FROZEN,
  "maximumLoads": null,
  "loadingStrategy": null,
  "loadedOrderIds": ["ORDER-1","ORDER-2"],
  "categories": ["COOLING_COMPARTMENT","SMALL_BOXES","DANGEROUS_GOODS"],
} satisfies RouteOptimizationTrailerCompartment

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationTrailerCompartment
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


