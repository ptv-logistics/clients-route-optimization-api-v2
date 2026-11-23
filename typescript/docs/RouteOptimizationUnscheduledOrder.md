
# RouteOptimizationUnscheduledOrder

Describes an unscheduled order.

## Properties

Name | Type
------------ | -------------
`id` | string
`schedulability` | [RouteOptimizationOrderSchedulability](RouteOptimizationOrderSchedulability.md)
`impossibleCombinations` | [Array&lt;RouteOptimizationUnscheduledOrderImpossibleCombination&gt;](RouteOptimizationUnscheduledOrderImpossibleCombination.md)
`details` | [Array&lt;RouteOptimizationUnscheduledOrderDetail&gt;](RouteOptimizationUnscheduledOrderDetail.md)

## Example

```typescript
import type { RouteOptimizationUnscheduledOrder } from ''

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "schedulability": null,
  "impossibleCombinations": null,
  "details": null,
} satisfies RouteOptimizationUnscheduledOrder

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationUnscheduledOrder
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


