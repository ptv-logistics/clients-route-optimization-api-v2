
# RouteOptimizationPickupOrder

A request to pickup an order and transport it to a depot. A pickup is required if the order is not already loaded, and must not be provided if it is.

## Properties

Name | Type
------------ | -------------
`id` | string
`pickup` | [RouteOptimizationTaskProperties](RouteOptimizationTaskProperties.md)
`delivery` | [RouteOptimizationDepotTaskProperties](RouteOptimizationDepotTaskProperties.md)
`properties` | [RouteOptimizationOrderProperties](RouteOptimizationOrderProperties.md)

## Example

```typescript
import type { RouteOptimizationPickupOrder } from ''

// TODO: Update the object below with actual values
const example = {
  "id": PICKUP-123,
  "pickup": null,
  "delivery": null,
  "properties": null,
} satisfies RouteOptimizationPickupOrder

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationPickupOrder
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


