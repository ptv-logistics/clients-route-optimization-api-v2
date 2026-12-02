
# RouteOptimizationChargingStationBreaks

Defines whether breaks can be taken while the vehicle or tractor is charging. * `ALLOW` - Breaks may be taken while the vehicle or tractor is charging. * `DISALLOW` - Breaks must not overlap with charging; they must be planned separately.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { RouteOptimizationChargingStationBreaks } from ''

// TODO: Update the object below with actual values
const example = {
} satisfies RouteOptimizationChargingStationBreaks

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationChargingStationBreaks
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


