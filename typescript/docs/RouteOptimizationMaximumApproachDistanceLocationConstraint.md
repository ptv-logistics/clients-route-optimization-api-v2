
# RouteOptimizationMaximumApproachDistanceLocationConstraint

Restricts the maximum distance a vehicle may travel on a single approach: the leg by which it reaches a stop, or the route\'s end location. The constraint applies to an approach whose start location matches the start location category and whose end location matches the end location category. Optionally filtered to vehicles matching a vehicle category.

## Properties

Name | Type
------------ | -------------
`startLocationCategory` | string
`endLocationCategory` | string
`value` | number
`vehicleCategory` | string
`resourceCategory` | string

## Example

```typescript
import type { RouteOptimizationMaximumApproachDistanceLocationConstraint } from ''

// TODO: Update the object below with actual values
const example = {
  "startLocationCategory": CUSTOMER,
  "endLocationCategory": CUSTOMER,
  "value": null,
  "vehicleCategory": SMALL_TRUCK,
  "resourceCategory": HAZMAT_LICENSE,
} satisfies RouteOptimizationMaximumApproachDistanceLocationConstraint

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationMaximumApproachDistanceLocationConstraint
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


