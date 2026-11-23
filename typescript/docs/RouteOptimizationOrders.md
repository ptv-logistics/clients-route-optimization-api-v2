
# RouteOptimizationOrders

A list of orders that should be scheduled by the optimization on the routes. If pickup orders or delivery orders are provided, at least one depot must be provided where the pickup orders can be delivered to or the delivery orders can be picked up from. The unique identifiers of the orders must by unique across the three types.

## Properties

Name | Type
------------ | -------------
`pickups` | [Array&lt;RouteOptimizationPickupOrder&gt;](RouteOptimizationPickupOrder.md)
`deliveries` | [Array&lt;RouteOptimizationDeliveryOrder&gt;](RouteOptimizationDeliveryOrder.md)
`pickupDeliveries` | [Array&lt;RouteOptimizationPickupDeliveryOrder&gt;](RouteOptimizationPickupDeliveryOrder.md)
`services` | [Array&lt;RouteOptimizationServiceOrder&gt;](RouteOptimizationServiceOrder.md)

## Example

```typescript
import type { RouteOptimizationOrders } from ''

// TODO: Update the object below with actual values
const example = {
  "pickups": null,
  "deliveries": null,
  "pickupDeliveries": null,
  "services": null,
} satisfies RouteOptimizationOrders

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOrders
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


