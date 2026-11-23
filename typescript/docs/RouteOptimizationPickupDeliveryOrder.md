
# RouteOptimizationPickupDeliveryOrder

A request to pickup and deliver an order from and to a specific location. A pickup is required if the order is not already loaded, and must not be provided if it is.

## Properties

Name | Type
------------ | -------------
`id` | string
`pickup` | [RouteOptimizationTaskProperties](RouteOptimizationTaskProperties.md)
`delivery` | [RouteOptimizationTaskProperties](RouteOptimizationTaskProperties.md)
`properties` | [RouteOptimizationOrderProperties](RouteOptimizationOrderProperties.md)

## Example

```typescript
import type { RouteOptimizationPickupDeliveryOrder } from ''

// TODO: Update the object below with actual values
const example = {
  "id": PICKUP-DELIVERY-123,
  "pickup": null,
  "delivery": null,
  "properties": null,
} satisfies RouteOptimizationPickupDeliveryOrder

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationPickupDeliveryOrder
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


