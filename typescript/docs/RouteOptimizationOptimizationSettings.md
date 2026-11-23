
# RouteOptimizationOptimizationSettings

General settings of the optimization.

## Properties

Name | Type
------------ | -------------
`duration` | number
`maximumStagnationDuration` | number

## Example

```typescript
import type { RouteOptimizationOptimizationSettings } from ''

// TODO: Update the object below with actual values
const example = {
  "duration": 7200,
  "maximumStagnationDuration": 1200,
} satisfies RouteOptimizationOptimizationSettings

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOptimizationSettings
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


