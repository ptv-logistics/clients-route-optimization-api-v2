
# RouteOptimizationRouteStart

A description of the location and time the route starts.

## Properties

Name | Type
------------ | -------------
`locationId` | string
`start` | Date
`duration` | number
`departure` | Date
`loadedOrders` | [Array&lt;RouteOptimizationResultLoadedOrder&gt;](RouteOptimizationResultLoadedOrder.md)

## Example

```typescript
import type { RouteOptimizationRouteStart } from ''

// TODO: Update the object below with actual values
const example = {
  "locationId": GHENT,
  "start": 2023-10-03T12:00Z,
  "duration": 1800,
  "departure": 2023-10-03T12:30Z,
  "loadedOrders": null,
} satisfies RouteOptimizationRouteStart

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationRouteStart
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


