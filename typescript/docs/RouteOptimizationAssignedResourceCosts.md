
# RouteOptimizationAssignedResourceCosts

The costs of the resource. Except for the fixed cost, which is charged once, every cost is summed over all the routes the resource is assigned to. Each of these routes is evaluated against the costs defined on this resource only, so the costs of other resources and of the vehicle on the same route are not included.

## Properties

Name | Type
------------ | -------------
`total` | number
`fixed` | number
`time` | number
`distance` | number
`vehicle` | number
`stop` | number
`load` | number
`repositioning` | number
`route` | number
`layover` | number

## Example

```typescript
import type { RouteOptimizationAssignedResourceCosts } from ''

// TODO: Update the object below with actual values
const example = {
  "total": 12.23,
  "fixed": 12.23,
  "time": 12.23,
  "distance": 12.23,
  "vehicle": null,
  "stop": 12.23,
  "load": 12.23,
  "repositioning": 12.23,
  "route": 12.23,
  "layover": 12.23,
} satisfies RouteOptimizationAssignedResourceCosts

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationAssignedResourceCosts
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


