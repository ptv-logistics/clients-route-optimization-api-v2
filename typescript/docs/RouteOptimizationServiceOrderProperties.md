
# RouteOptimizationServiceOrderProperties

Information about the order.

## Properties

Name | Type
------------ | -------------
`outsourcingCost` | number
`insourcingRevenue` | number
`categories` | Array&lt;string&gt;
`annotations` | [Array&lt;RouteOptimizationAnnotation&gt;](RouteOptimizationAnnotation.md)

## Example

```typescript
import type { RouteOptimizationServiceOrderProperties } from ''

// TODO: Update the object below with actual values
const example = {
  "outsourcingCost": 50,
  "insourcingRevenue": 50,
  "categories": ["MAINTENANCE"],
  "annotations": [{"key":"customerNumber","value":"C-10442"},{"key":"purchaseOrder","value":"PO-2026-0042"},{"key":"driverNote","value":"Ring twice, side entrance."}],
} satisfies RouteOptimizationServiceOrderProperties

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationServiceOrderProperties
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


