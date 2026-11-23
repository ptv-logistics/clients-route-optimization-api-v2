
# RouteOptimizationOrderConstraints

Describes constraints on the way orders can be scheduled together on routes.

## Properties

Name | Type
------------ | -------------
`respectedSequences` | [Array&lt;RouteOptimizationRespectedOrderSequence&gt;](RouteOptimizationRespectedOrderSequence.md)
`loadingIncompatibilities` | [Array&lt;RouteOptimizationOrderLoadingIncompatibilityConstraint&gt;](RouteOptimizationOrderLoadingIncompatibilityConstraint.md)
`schedulingIncompatibilities` | [Array&lt;RouteOptimizationOrderSchedulingIncompatibilityConstraint&gt;](RouteOptimizationOrderSchedulingIncompatibilityConstraint.md)

## Example

```typescript
import type { RouteOptimizationOrderConstraints } from ''

// TODO: Update the object below with actual values
const example = {
  "respectedSequences": null,
  "loadingIncompatibilities": null,
  "schedulingIncompatibilities": null,
} satisfies RouteOptimizationOrderConstraints

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOrderConstraints
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


