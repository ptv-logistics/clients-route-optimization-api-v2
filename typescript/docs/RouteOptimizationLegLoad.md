
# RouteOptimizationLegLoad

Describes the used capacity of the vehicle or trailer for a certain dimension.

## Properties

Name | Type
------------ | -------------
`dimension` | string
`absolute` | number
`relative` | number

## Example

```typescript
import type { RouteOptimizationLegLoad } from ''

// TODO: Update the object below with actual values
const example = {
  "dimension": null,
  "absolute": 3.001,
  "relative": 0.001,
} satisfies RouteOptimizationLegLoad

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationLegLoad
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


