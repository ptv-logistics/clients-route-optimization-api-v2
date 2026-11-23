
# RouteOptimizationDurationModifier

The modifications that should be made to the duration. At least one property should be provided.

## Properties

Name | Type
------------ | -------------
`factor` | number
`extra` | number

## Example

```typescript
import type { RouteOptimizationDurationModifier } from ''

// TODO: Update the object below with actual values
const example = {
  "factor": 0.5,
  "extra": 60,
} satisfies RouteOptimizationDurationModifier

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationDurationModifier
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


