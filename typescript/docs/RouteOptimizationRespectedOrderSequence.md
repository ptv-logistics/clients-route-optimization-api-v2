
# RouteOptimizationRespectedOrderSequence

A sequence that must be respected when scheduling routes. Orders belonging to a category that occurs earlier in the sequence must be delivered before an order belonging to a category later in the sequence can be picked up.

## Properties

Name | Type
------------ | -------------
`orderCategories` | Set&lt;string&gt;
`vehicleCategory` | string
`resourceCategory` | string

## Example

```typescript
import type { RouteOptimizationRespectedOrderSequence } from ''

// TODO: Update the object below with actual values
const example = {
  "orderCategories": ["FOOD","DIRT"],
  "vehicleCategory": SMALL_TRUCK,
  "resourceCategory": HAZMAT_LICENSE,
} satisfies RouteOptimizationRespectedOrderSequence

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationRespectedOrderSequence
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


