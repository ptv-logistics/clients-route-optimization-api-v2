
# RouteOptimizationChargingStateOfCharge

Describes the vehicle\'s or tractor\'s battery energy level before and after a charging event.

## Properties

Name | Type
------------ | -------------
`before` | number
`after` | number

## Example

```typescript
import type { RouteOptimizationChargingStateOfCharge } from ''

// TODO: Update the object below with actual values
const example = {
  "before": 0.2,
  "after": 0.8,
} satisfies RouteOptimizationChargingStateOfCharge

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationChargingStateOfCharge
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


