
# RouteOptimizationRequestSummary

A summary of the key parameters from the optimization request, providing an overview of the problem size and constraints.

## Properties

Name | Type
------------ | -------------
`duration` | number
`numberOfLocations` | number
`numberOfOrders` | number
`numberOfVehicles` | number
`numberOfResources` | number
`numberOfDepots` | number

## Example

```typescript
import type { RouteOptimizationRequestSummary } from ''

// TODO: Update the object below with actual values
const example = {
  "duration": 7200,
  "numberOfLocations": 1234,
  "numberOfOrders": 1000,
  "numberOfVehicles": 97,
  "numberOfResources": 97,
  "numberOfDepots": 20,
} satisfies RouteOptimizationRequestSummary

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationRequestSummary
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


