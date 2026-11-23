
# RouteOptimizationBreakConstraints

Describes constraints on where breaks can be scheduled on routes.

## Properties

Name | Type
------------ | -------------
`forbiddenPositions` | [Array&lt;RouteOptimizationForbiddenBreakPosition&gt;](RouteOptimizationForbiddenBreakPosition.md)

## Example

```typescript
import type { RouteOptimizationBreakConstraints } from ''

// TODO: Update the object below with actual values
const example = {
  "forbiddenPositions": null,
} satisfies RouteOptimizationBreakConstraints

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationBreakConstraints
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


