
# RouteOptimizationTaskConstraints

Constraints on the way tasks can be scheduled together on routes.

## Properties

Name | Type
------------ | -------------
`groups` | [Array&lt;RouteOptimizationTaskGroup&gt;](RouteOptimizationTaskGroup.md)
`respectedSequences` | [Array&lt;RouteOptimizationRespectedTaskSequence&gt;](RouteOptimizationRespectedTaskSequence.md)
`forbiddenSequences` | [Array&lt;RouteOptimizationForbiddenTaskSequence&gt;](RouteOptimizationForbiddenTaskSequence.md)
`loadingIncompatibilities` | [Array&lt;RouteOptimizationTaskLoadingIncompatibilityConstraint&gt;](RouteOptimizationTaskLoadingIncompatibilityConstraint.md)

## Example

```typescript
import type { RouteOptimizationTaskConstraints } from ''

// TODO: Update the object below with actual values
const example = {
  "groups": null,
  "respectedSequences": null,
  "forbiddenSequences": null,
  "loadingIncompatibilities": null,
} satisfies RouteOptimizationTaskConstraints

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationTaskConstraints
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


