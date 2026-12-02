
# RouteOptimizationTractorBattery

Physical properties of the battery of an electric tractor. The state of charge applies to each route of the tractor separately. Check your individual price plan or contract to see whether or not the request may contain a battery.

## Properties

Name | Type
------------ | -------------
`capacity` | number
`stateOfCharge` | [RouteOptimizationBatteryStateOfCharge](RouteOptimizationBatteryStateOfCharge.md)
`consumption` | [RouteOptimizationBatteryConsumption](RouteOptimizationBatteryConsumption.md)

## Example

```typescript
import type { RouteOptimizationTractorBattery } from ''

// TODO: Update the object below with actual values
const example = {
  "capacity": 67.2,
  "stateOfCharge": null,
  "consumption": null,
} satisfies RouteOptimizationTractorBattery

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationTractorBattery
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


