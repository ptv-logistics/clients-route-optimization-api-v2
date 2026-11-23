
# RouteOptimizationOrderResourceCombinationConstraint

A constraint on the combination of orders and resources belonging to a certain category.

## Properties

Name | Type
------------ | -------------
`type` | [RouteOptimizationOrderResourceCombinationConstraintType](RouteOptimizationOrderResourceCombinationConstraintType.md)
`orderCategory` | string
`resourceCategory` | string

## Example

```typescript
import type { RouteOptimizationOrderResourceCombinationConstraint } from ''

// TODO: Update the object below with actual values
const example = {
  "type": null,
  "orderCategory": CHEESE,
  "resourceCategory": DRIVER,
} satisfies RouteOptimizationOrderResourceCombinationConstraint

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOrderResourceCombinationConstraint
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


