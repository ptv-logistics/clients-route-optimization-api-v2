
# RouteOptimizationBatteryConsumption

Describes the consumption rate of the battery.

## Properties

Name | Type
------------ | -------------
`perHundredKilometers` | number
`loads` | [Array&lt;RouteOptimizationLoadBatteryConsumption&gt;](RouteOptimizationLoadBatteryConsumption.md)

## Example

```typescript
import type { RouteOptimizationBatteryConsumption } from ''

// TODO: Update the object below with actual values
const example = {
  "perHundredKilometers": 16.8,
  "loads": null,
} satisfies RouteOptimizationBatteryConsumption

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationBatteryConsumption
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


