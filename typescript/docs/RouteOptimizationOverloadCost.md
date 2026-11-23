
# RouteOptimizationOverloadCost

Defines an extra cost that is applied whenever an order is loaded and the total load exceeds the specified threshold.

## Properties

Name | Type
------------ | -------------
`dimension` | string
`threshold` | number
`extraPerUnit` | number

## Example

```typescript
import type { RouteOptimizationOverloadCost } from ''

// TODO: Update the object below with actual values
const example = {
  "dimension": WEIGHT,
  "threshold": 40,
  "extraPerUnit": null,
} satisfies RouteOptimizationOverloadCost

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOverloadCost
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


