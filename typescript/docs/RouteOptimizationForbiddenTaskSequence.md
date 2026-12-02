
# RouteOptimizationForbiddenTaskSequence

Constrains tasks belonging a certain category to be executed before tasks belonging to another category on the route.

## Properties

Name | Type
------------ | -------------
`firstTaskCategory` | string
`type` | [RouteOptimizationForbiddenTaskSequenceType](RouteOptimizationForbiddenTaskSequenceType.md)
`secondTaskCategory` | string
`vehicleCategory` | string
`resourceCategory` | string

## Example

```typescript
import type { RouteOptimizationForbiddenTaskSequence } from ''

// TODO: Update the object below with actual values
const example = {
  "firstTaskCategory": BLACK_PAINT,
  "type": null,
  "secondTaskCategory": WHITE_PAINT,
  "vehicleCategory": VAN,
  "resourceCategory": HAZMAT_LICENSE,
} satisfies RouteOptimizationForbiddenTaskSequence

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationForbiddenTaskSequence
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


