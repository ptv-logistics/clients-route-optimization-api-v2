
# RouteOptimizationOrderProperties

Information about the order.

## Properties

Name | Type
------------ | -------------
`loads` | [Array&lt;RouteOptimizationLoad&gt;](RouteOptimizationLoad.md)
`repositioningEffort` | number
`outsourcingCost` | number
`insourcingRevenue` | number
`categories` | Array&lt;string&gt;
`annotations` | [Array&lt;RouteOptimizationAnnotation&gt;](RouteOptimizationAnnotation.md)

## Example

```typescript
import type { RouteOptimizationOrderProperties } from ''

// TODO: Update the object below with actual values
const example = {
  "loads": null,
  "repositioningEffort": 100,
  "outsourcingCost": 50,
  "insourcingRevenue": 50,
  "categories": ["FRESH"],
  "annotations": [{"key":"customerNumber","value":"C-10442"},{"key":"purchaseOrder","value":"PO-2026-0042"},{"key":"driverNote","value":"Ring twice, side entrance."}],
} satisfies RouteOptimizationOrderProperties

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOrderProperties
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


