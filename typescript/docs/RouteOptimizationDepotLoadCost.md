
# RouteOptimizationDepotLoadCost

Defines a cost that is applied per batch of load handled at a depot for a specific dimension.

## Properties

Name | Type
------------ | -------------
`dimension` | string
`batchSize` | number
`costPerBatch` | number
`orderCategory` | string

## Example

```typescript
import type { RouteOptimizationDepotLoadCost } from ''

// TODO: Update the object below with actual values
const example = {
  "dimension": VOLUME,
  "batchSize": null,
  "costPerBatch": null,
  "orderCategory": FROZEN,
} satisfies RouteOptimizationDepotLoadCost

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationDepotLoadCost
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


