
# RouteOptimizationUnscheduledOrderImpossibleCombination

Describes an intrinsic conflict between an order and another API entity such as vehicles, depots, resources, etc. When a conflict between an order and an entity is detected, the order can never be combined with this entity.

## Properties

Name | Type
------------ | -------------
`entity` | string
`absolute` | number
`relative` | number

## Example

```typescript
import type { RouteOptimizationUnscheduledOrderImpossibleCombination } from ''

// TODO: Update the object below with actual values
const example = {
  "entity": null,
  "absolute": null,
  "relative": null,
} satisfies RouteOptimizationUnscheduledOrderImpossibleCombination

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationUnscheduledOrderImpossibleCombination
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


