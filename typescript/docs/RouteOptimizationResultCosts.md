
# RouteOptimizationResultCosts

The costs of the optimization result.

## Properties

Name | Type
------------ | -------------
`grossTotal` | number
`netTotal` | number
`routes` | number
`outsourcing` | number
`insourcing` | number
`unusedVehicles` | number
`unusedResources` | number
`vehicleSlots` | number
`depotLoads` | number
`resources` | number
`orderSchedulingIncompatibilities` | number

## Example

```typescript
import type { RouteOptimizationResultCosts } from ''

// TODO: Update the object below with actual values
const example = {
  "grossTotal": 1234.5,
  "netTotal": 1234.5,
  "routes": 1234.5,
  "outsourcing": 1234.5,
  "insourcing": 1234.5,
  "unusedVehicles": 1234.5,
  "unusedResources": 1234.5,
  "vehicleSlots": 1234.5,
  "depotLoads": 1234.5,
  "resources": 1234.5,
  "orderSchedulingIncompatibilities": 1234.5,
} satisfies RouteOptimizationResultCosts

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationResultCosts
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


