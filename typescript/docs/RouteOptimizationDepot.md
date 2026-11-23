
# RouteOptimizationDepot

A depot where pickup orders can be delivered to or delivery orders can be picked up from. When stopping at a depot, first pickup orders are unloaded. Afterwards delivery orders can be loaded in the vehicle. When providing pickup or delivery orders, at least one depot should be specified.

## Properties

Name | Type
------------ | -------------
`id` | string
`locationId` | string
`timeSlotIds` | Array&lt;string&gt;
`categories` | Array&lt;string&gt;
`costs` | [RouteOptimizationDepotCosts](RouteOptimizationDepotCosts.md)
`constraints` | [RouteOptimizationDepotConstraints](RouteOptimizationDepotConstraints.md)
`annotations` | [Array&lt;RouteOptimizationAnnotation&gt;](RouteOptimizationAnnotation.md)

## Example

```typescript
import type { RouteOptimizationDepot } from ''

// TODO: Update the object below with actual values
const example = {
  "id": DEPOT-123,
  "locationId": GHENT,
  "timeSlotIds": ["MORNING","NOON"],
  "categories": ["GHENT","FRESH"],
  "costs": null,
  "constraints": null,
  "annotations": [{"key":"customerNumber","value":"C-10442"},{"key":"purchaseOrder","value":"PO-2026-0042"},{"key":"driverNote","value":"Ring twice, side entrance."}],
} satisfies RouteOptimizationDepot

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationDepot
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


