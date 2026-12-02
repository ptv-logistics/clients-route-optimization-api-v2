
# RouteOptimizationRespectedTaskSequence

A sequence that must be respected when scheduling routes. Tasks with a category that occurs earlier in the sequence must be scheduled in the route before a task with a category later in the sequence.

## Properties

Name | Type
------------ | -------------
`taskCategories` | Set&lt;string&gt;
`vehicleCategory` | string
`resourceCategory` | string
`scope` | [RouteOptimizationRespectedTaskSequenceScope](RouteOptimizationRespectedTaskSequenceScope.md)

## Example

```typescript
import type { RouteOptimizationRespectedTaskSequence } from ''

// TODO: Update the object below with actual values
const example = {
  "taskCategories": ["MORNING","AFTERNOON","EVENING"],
  "vehicleCategory": SMALL_TRUCK,
  "resourceCategory": HAZMAT_LICENSE,
  "scope": null,
} satisfies RouteOptimizationRespectedTaskSequence

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationRespectedTaskSequence
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


