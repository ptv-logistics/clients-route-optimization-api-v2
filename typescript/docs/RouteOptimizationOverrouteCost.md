
# RouteOptimizationOverrouteCost

Specifies an extra fixed cost and an increased cost per route if the number of routes assigned to the asset exceeds a threshold. Either the fixed cost or the extra cost per route must not be zero.

## Properties

Name | Type
------------ | -------------
`threshold` | number
`extraFixed` | number
`extraPerRoute` | number

## Example

```typescript
import type { RouteOptimizationOverrouteCost } from ''

// TODO: Update the object below with actual values
const example = {
  "threshold": null,
  "extraFixed": null,
  "extraPerRoute": null,
} satisfies RouteOptimizationOverrouteCost

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOverrouteCost
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


