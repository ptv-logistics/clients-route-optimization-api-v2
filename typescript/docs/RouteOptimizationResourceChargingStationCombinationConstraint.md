
# RouteOptimizationResourceChargingStationCombinationConstraint

A constraint on the combination of resources and charging stations belonging to a certain category.

## Properties

Name | Type
------------ | -------------
`type` | [RouteOptimizationResourceChargingStationCombinationConstraintType](RouteOptimizationResourceChargingStationCombinationConstraintType.md)
`resourceCategory` | string
`chargingStationCategory` | string

## Example

```typescript
import type { RouteOptimizationResourceChargingStationCombinationConstraint } from ''

// TODO: Update the object below with actual values
const example = {
  "type": null,
  "resourceCategory": CCS2,
  "chargingStationCategory": CCS2,
} satisfies RouteOptimizationResourceChargingStationCombinationConstraint

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationResourceChargingStationCombinationConstraint
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


