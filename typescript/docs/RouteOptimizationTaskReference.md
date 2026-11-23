
# RouteOptimizationTaskReference

A reference to the pickup, delivery or service task of an order.

## Properties

Name | Type
------------ | -------------
`orderId` | string
`type` | [RouteOptimizationTaskType](RouteOptimizationTaskType.md)

## Example

```typescript
import type { RouteOptimizationTaskReference } from ''

// TODO: Update the object below with actual values
const example = {
  "orderId": ORDER-123,
  "type": null,
} satisfies RouteOptimizationTaskReference

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationTaskReference
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


