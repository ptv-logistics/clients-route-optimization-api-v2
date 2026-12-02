
# RouteOptimizationLegStateOfCharge

Indicates the vehicle\'s or tractor\'s battery energy level at the start and end of a leg.

## Properties

Name | Type
------------ | -------------
`departure` | number
`arrival` | number

## Example

```typescript
import type { RouteOptimizationLegStateOfCharge } from ''

// TODO: Update the object below with actual values
const example = {
  "departure": 0.5,
  "arrival": 0.3,
} satisfies RouteOptimizationLegStateOfCharge

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationLegStateOfCharge
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


