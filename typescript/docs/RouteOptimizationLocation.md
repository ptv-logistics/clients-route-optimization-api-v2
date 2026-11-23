
# RouteOptimizationLocation

A specific location where goods have to be picked up or delivered, layovers can be scheduled, or vehicles are located.

## Properties

Name | Type
------------ | -------------
`id` | string
`latitude` | number
`longitude` | number
`matchSideOfStreet` | boolean
`stopProperties` | [RouteOptimizationStopProperties](RouteOptimizationStopProperties.md)
`chargingStations` | [Array&lt;RouteOptimizationChargingStation&gt;](RouteOptimizationChargingStation.md)
`layover` | [RouteOptimizationLayoverCondition](RouteOptimizationLayoverCondition.md)
`categories` | Array&lt;string&gt;
`annotations` | [Array&lt;RouteOptimizationAnnotation&gt;](RouteOptimizationAnnotation.md)

## Example

```typescript
import type { RouteOptimizationLocation } from ''

// TODO: Update the object below with actual values
const example = {
  "id": LOCATION-123,
  "latitude": 50.95136607213874,
  "longitude": 3.8068358460359364,
  "matchSideOfStreet": null,
  "stopProperties": null,
  "chargingStations": null,
  "layover": null,
  "categories": ["GERMANY"],
  "annotations": [{"key":"customerNumber","value":"C-10442"},{"key":"purchaseOrder","value":"PO-2026-0042"},{"key":"driverNote","value":"Ring twice, side entrance."}],
} satisfies RouteOptimizationLocation

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationLocation
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


