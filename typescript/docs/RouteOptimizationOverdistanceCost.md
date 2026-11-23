
# RouteOptimizationOverdistanceCost

Specifies an extra fixed cost and an increased cost per kilometer if the total distance of a route exceeds a threshold. Either the fixed cost or the extra cost per kilometer must not be zero.

## Properties

Name | Type
------------ | -------------
`threshold` | number
`extraFixed` | number
`extraPerKilometer` | number

## Example

```typescript
import type { RouteOptimizationOverdistanceCost } from ''

// TODO: Update the object below with actual values
const example = {
  "threshold": null,
  "extraFixed": null,
  "extraPerKilometer": null,
} satisfies RouteOptimizationOverdistanceCost

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOverdistanceCost
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


