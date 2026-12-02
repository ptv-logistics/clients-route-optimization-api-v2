
# RouteOptimizationRouteCosts

Metrics providing insights into the costs of a route, broken down by cost category. Each category combines the costs of the vehicle, if the route has one, with those of every resource assigned to the route: the costs of each of them are evaluated separately against the route and added up. Costs that a resource charges for being assigned to a route, regardless of the route itself, such as its fixed cost, are reported in the costs of that resource instead. Categories a given route does not incur are reported as 0.

## Properties

Name | Type
------------ | -------------
`total` | number
`fixed` | number
`time` | number
`distance` | number
`stop` | number
`appointment` | number
`load` | number
`repositioning` | number
`orderVehicle` | number
`orderResource` | number
`resourceVehicle` | number
`charging` | number

## Example

```typescript
import type { RouteOptimizationRouteCosts } from ''

// TODO: Update the object below with actual values
const example = {
  "total": 3.5,
  "fixed": 3.5,
  "time": 3.5,
  "distance": 3.5,
  "stop": 3.5,
  "appointment": 3.5,
  "load": 3.5,
  "repositioning": 3.5,
  "orderVehicle": 3.5,
  "orderResource": 3.5,
  "resourceVehicle": 3.5,
  "charging": 3.5,
} satisfies RouteOptimizationRouteCosts

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationRouteCosts
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


