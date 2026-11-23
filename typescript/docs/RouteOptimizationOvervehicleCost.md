
# RouteOptimizationOvervehicleCost

**Deprecated: use `OverrouteCost` instead.** Specifies an extra fixed cost and an increased cost per vehicle if the number of vehicles assigned to the resource exceeds a threshold. Either the fixed cost or the extra cost per vehicle must not be zero.

## Properties

Name | Type
------------ | -------------
`threshold` | number
`extraFixed` | number
`extraPerVehicle` | number

## Example

```typescript
import type { RouteOptimizationOvervehicleCost } from ''

// TODO: Update the object below with actual values
const example = {
  "threshold": null,
  "extraFixed": null,
  "extraPerVehicle": null,
} satisfies RouteOptimizationOvervehicleCost

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOvervehicleCost
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


