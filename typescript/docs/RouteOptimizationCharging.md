
# RouteOptimizationCharging

Charging planned in the route based on the vehicle\'s or tractor\'s requirements.

## Properties

Name | Type
------------ | -------------
`start` | Date
`duration` | number
`stateOfCharge` | [RouteOptimizationChargingStateOfCharge](RouteOptimizationChargingStateOfCharge.md)
`chargingStationId` | string
`end` | Date

## Example

```typescript
import type { RouteOptimizationCharging } from ''

// TODO: Update the object below with actual values
const example = {
  "start": 2023-10-03T11:00Z,
  "duration": 1800,
  "stateOfCharge": null,
  "chargingStationId": CHARGING-STATION-100kW,
  "end": 2023-10-03T11:30Z,
} satisfies RouteOptimizationCharging

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationCharging
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


