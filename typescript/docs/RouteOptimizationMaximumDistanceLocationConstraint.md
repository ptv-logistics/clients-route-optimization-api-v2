
# RouteOptimizationMaximumDistanceLocationConstraint

Restricts the maximum distance a vehicle may travel without visiting a location matching the specified location category condition. Optionally filtered to vehicles matching a vehicle category condition.

## Properties

Name | Type
------------ | -------------
`locationCategory` | string
`value` | number
`vehicleCategory` | string
`resourceCategory` | string

## Example

```typescript
import type { RouteOptimizationMaximumDistanceLocationConstraint } from ''

// TODO: Update the object below with actual values
const example = {
  "locationCategory": DEPOT,
  "value": null,
  "vehicleCategory": SMALL_TRUCK,
  "resourceCategory": HAZMAT_LICENSE,
} satisfies RouteOptimizationMaximumDistanceLocationConstraint

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationMaximumDistanceLocationConstraint
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


