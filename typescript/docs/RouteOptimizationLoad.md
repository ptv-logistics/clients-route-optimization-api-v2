
# RouteOptimizationLoad

For an order this describes how much capacity for a certain dimension is needed in the vehicle. For a vehicle or a compartment, this describes its capacity for a certain dimension. For each dimension, the sum of the values of orders loaded into the vehicle or compartment must be lower than or equal to the value of the vehicle or compartment.

## Properties

Name | Type
------------ | -------------
`dimension` | string
`value` | number

## Example

```typescript
import type { RouteOptimizationLoad } from ''

// TODO: Update the object below with actual values
const example = {
  "dimension": VOLUME,
  "value": 3.5,
} satisfies RouteOptimizationLoad

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationLoad
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


