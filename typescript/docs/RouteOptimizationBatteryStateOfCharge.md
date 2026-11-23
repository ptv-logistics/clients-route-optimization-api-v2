
# RouteOptimizationBatteryStateOfCharge

Defines and constrains the battery energy level.

## Properties

Name | Type
------------ | -------------
`initial` | number
`minimum` | number
`minimumAfterCharging` | number
`minimumAtEnd` | number

## Example

```typescript
import type { RouteOptimizationBatteryStateOfCharge } from ''

// TODO: Update the object below with actual values
const example = {
  "initial": 0.8,
  "minimum": 0.2,
  "minimumAfterCharging": 0.2,
  "minimumAtEnd": 0.2,
} satisfies RouteOptimizationBatteryStateOfCharge

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationBatteryStateOfCharge
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


