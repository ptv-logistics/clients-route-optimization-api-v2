
# RouteOptimizationOrderSchedulingIncompatibilityOption

An option within an order scheduling incompatibility that identifies a group of orders by category. When the option is not selected by the optimization, all orders matching the category are excluded. A single option may match at most 10 orders.

## Properties

Name | Type
------------ | -------------
`orderCategory` | string
`cost` | number

## Example

```typescript
import type { RouteOptimizationOrderSchedulingIncompatibilityOption } from ''

// TODO: Update the object below with actual values
const example = {
  "orderCategory": CHEESE,
  "cost": null,
} satisfies RouteOptimizationOrderSchedulingIncompatibilityOption

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOrderSchedulingIncompatibilityOption
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


