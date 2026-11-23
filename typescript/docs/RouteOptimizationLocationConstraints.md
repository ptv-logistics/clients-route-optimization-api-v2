
# RouteOptimizationLocationConstraints

Describes constraints on the way locations can be visited on routes.

## Properties

Name | Type
------------ | -------------
`forbiddenBreakPositions` | [Array&lt;RouteOptimizationForbiddenBreakPositionsLocationConstraint&gt;](RouteOptimizationForbiddenBreakPositionsLocationConstraint.md)
`maximumStops` | [Array&lt;RouteOptimizationMaximumStopsLocationConstraint&gt;](RouteOptimizationMaximumStopsLocationConstraint.md)
`maximumDistances` | [Array&lt;RouteOptimizationMaximumDistanceLocationConstraint&gt;](RouteOptimizationMaximumDistanceLocationConstraint.md)
`maximumApproachDistances` | [Array&lt;RouteOptimizationMaximumApproachDistanceLocationConstraint&gt;](RouteOptimizationMaximumApproachDistanceLocationConstraint.md)

## Example

```typescript
import type { RouteOptimizationLocationConstraints } from ''

// TODO: Update the object below with actual values
const example = {
  "forbiddenBreakPositions": null,
  "maximumStops": null,
  "maximumDistances": null,
  "maximumApproachDistances": null,
} satisfies RouteOptimizationLocationConstraints

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationLocationConstraints
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


