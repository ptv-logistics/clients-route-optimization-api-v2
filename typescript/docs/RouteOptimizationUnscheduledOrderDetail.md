
# RouteOptimizationUnscheduledOrderDetail

Describes why the optimization struggles to schedule the order.

## Properties

Name | Type
------------ | -------------
`reason` | string
`impossibleCombinations` | [Array&lt;RouteOptimizationUnscheduledOrderImpossibleCombination&gt;](RouteOptimizationUnscheduledOrderImpossibleCombination.md)

## Example

```typescript
import type { RouteOptimizationUnscheduledOrderDetail } from ''

// TODO: Update the object below with actual values
const example = {
  "reason": null,
  "impossibleCombinations": null,
} satisfies RouteOptimizationUnscheduledOrderDetail

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationUnscheduledOrderDetail
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


