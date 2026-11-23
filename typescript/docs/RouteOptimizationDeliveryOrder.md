
# RouteOptimizationDeliveryOrder

An order to deliver goods, which are picked up from a depot. A pickup must not be provided if the order is already loaded.

## Properties

Name | Type
------------ | -------------
`id` | string
`pickup` | [RouteOptimizationDepotTaskProperties](RouteOptimizationDepotTaskProperties.md)
`delivery` | [RouteOptimizationTaskProperties](RouteOptimizationTaskProperties.md)
`properties` | [RouteOptimizationOrderProperties](RouteOptimizationOrderProperties.md)

## Example

```typescript
import type { RouteOptimizationDeliveryOrder } from ''

// TODO: Update the object below with actual values
const example = {
  "id": DELIVERY-123,
  "pickup": null,
  "delivery": null,
  "properties": null,
} satisfies RouteOptimizationDeliveryOrder

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationDeliveryOrder
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


