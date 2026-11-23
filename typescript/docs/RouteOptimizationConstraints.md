
# RouteOptimizationConstraints

Constraints that should be taken into account by optimization.

## Properties

Name | Type
------------ | -------------
`combinations` | [RouteOptimizationCombinationConstraints](RouteOptimizationCombinationConstraints.md)
`orders` | [RouteOptimizationOrderConstraints](RouteOptimizationOrderConstraints.md)
`tasks` | [RouteOptimizationTaskConstraints](RouteOptimizationTaskConstraints.md)
`breaks` | [RouteOptimizationBreakConstraints](RouteOptimizationBreakConstraints.md)
`locations` | [RouteOptimizationLocationConstraints](RouteOptimizationLocationConstraints.md)

## Example

```typescript
import type { RouteOptimizationConstraints } from ''

// TODO: Update the object below with actual values
const example = {
  "combinations": null,
  "orders": null,
  "tasks": null,
  "breaks": null,
  "locations": null,
} satisfies RouteOptimizationConstraints

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationConstraints
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


