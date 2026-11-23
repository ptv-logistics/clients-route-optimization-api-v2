
# RouteOptimizationLoadBatteryConsumption

Describes the kWh consumption for a specific dimension.

## Properties

Name | Type
------------ | -------------
`dimension` | string
`perUnitPerHundredKilometers` | number

## Example

```typescript
import type { RouteOptimizationLoadBatteryConsumption } from ''

// TODO: Update the object below with actual values
const example = {
  "dimension": VOLUME,
  "perUnitPerHundredKilometers": 0.003,
} satisfies RouteOptimizationLoadBatteryConsumption

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationLoadBatteryConsumption
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


