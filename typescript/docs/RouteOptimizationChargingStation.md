
# RouteOptimizationChargingStation

Specifies the type of charging station that can be used to charge an electric vehicle or tractor.

## Properties

Name | Type
------------ | -------------
`id` | string
`categories` | Array&lt;string&gt;
`maximumPower` | number
`costs` | [RouteOptimizationChargingStationCosts](RouteOptimizationChargingStationCosts.md)
`preparationDuration` | number
`completionDuration` | number
`breaks` | [RouteOptimizationChargingStationBreaks](RouteOptimizationChargingStationBreaks.md)

## Example

```typescript
import type { RouteOptimizationChargingStation } from ''

// TODO: Update the object below with actual values
const example = {
  "id": CHARGING-STATION-100kW,
  "categories": ["CHADEMO","CCS_TYPE_1"],
  "maximumPower": 100,
  "costs": null,
  "preparationDuration": 300,
  "completionDuration": 180,
  "breaks": null,
} satisfies RouteOptimizationChargingStation

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationChargingStation
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


