
# RouteOptimizationChargingStructure

Scheduled charging on a route.

## Properties

Name | Type
------------ | -------------
`start` | Date
`duration` | number
`locationId` | string
`chargingStationId` | string

## Example

```typescript
import type { RouteOptimizationChargingStructure } from ''

// TODO: Update the object below with actual values
const example = {
  "start": 2023-10-03T11:00Z,
  "duration": 1800,
  "locationId": GHENT,
  "chargingStationId": CHARGING-STATION-100kW,
} satisfies RouteOptimizationChargingStructure

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationChargingStructure
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


