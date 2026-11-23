
# RouteOptimizationRepositioningEffortCost

Specifies an increased cost per effort if the route\'s repositioning effort goes above a threshold. When two orders are loaded into the same compartment and delivered in the reverse order, we refer to them as a non-last-in-first-out (non-LIFO) pair. Any non-LIFO pair of orders requires repositioning, as the last picked-up order obstructs the first order that needs to be delivered. The effort involved in this repositioning is the minimum effort required for the two orders. The total repositioning effort for the route is the sum of the repositioning efforts for all non-LIFO pairs of orders.

## Properties

Name | Type
------------ | -------------
`threshold` | number
`extraPerEffort` | number

## Example

```typescript
import type { RouteOptimizationRepositioningEffortCost } from ''

// TODO: Update the object below with actual values
const example = {
  "threshold": null,
  "extraPerEffort": null,
} satisfies RouteOptimizationRepositioningEffortCost

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationRepositioningEffortCost
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


