
# RouteOptimizationOrderSchedulingIncompatibilityConstraint

Defines a set of order options, where each option identifies a group of orders by category. The optimization selects at most the specified number of options to schedule. Orders belonging to non-selected options are excluded by the optimization.

## Properties

Name | Type
------------ | -------------
`options` | [Array&lt;RouteOptimizationOrderSchedulingIncompatibilityOption&gt;](RouteOptimizationOrderSchedulingIncompatibilityOption.md)
`maximumOptions` | number

## Example

```typescript
import type { RouteOptimizationOrderSchedulingIncompatibilityConstraint } from ''

// TODO: Update the object below with actual values
const example = {
  "options": null,
  "maximumOptions": null,
} satisfies RouteOptimizationOrderSchedulingIncompatibilityConstraint

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOrderSchedulingIncompatibilityConstraint
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


