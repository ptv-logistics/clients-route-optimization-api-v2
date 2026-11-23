
# RouteOptimizationCompartmentLegLoads

Describes the used capacities of a single compartment of the vehicle on a leg.

## Properties

Name | Type
------------ | -------------
`compartmentId` | string
`loads` | [Array&lt;RouteOptimizationLegLoad&gt;](RouteOptimizationLegLoad.md)

## Example

```typescript
import type { RouteOptimizationCompartmentLegLoads } from ''

// TODO: Update the object below with actual values
const example = {
  "compartmentId": null,
  "loads": null,
} satisfies RouteOptimizationCompartmentLegLoads

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationCompartmentLegLoads
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


