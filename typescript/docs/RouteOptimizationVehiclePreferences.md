
# RouteOptimizationVehiclePreferences

Defines preferences for routes assigned to this vehicle that are not reflected in the cost. These preferences guide the optimization process, which **may result in increased costs** as a tradeoff for meeting them.

## Properties

Name | Type
------------ | -------------
`compactness` | number
`routeDuration` | [RouteOptimizationRouteDurationPreference](RouteOptimizationRouteDurationPreference.md)
`routeDurationBalancing` | number

## Example

```typescript
import type { RouteOptimizationVehiclePreferences } from ''

// TODO: Update the object below with actual values
const example = {
  "compactness": 0.5,
  "routeDuration": null,
  "routeDurationBalancing": 0.5,
} satisfies RouteOptimizationVehiclePreferences

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationVehiclePreferences
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


