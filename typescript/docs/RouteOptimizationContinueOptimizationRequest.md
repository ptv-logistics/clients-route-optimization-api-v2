
# RouteOptimizationContinueOptimizationRequest

The settings needed to continue an optimization.

## Properties

Name | Type
------------ | -------------
`description` | string
`settings` | [RouteOptimizationOptimizationSettings](RouteOptimizationOptimizationSettings.md)
`routes` | [Array&lt;RouteOptimizationRouteReconstructionStructure&gt;](RouteOptimizationRouteReconstructionStructure.md)

## Example

```typescript
import type { RouteOptimizationContinueOptimizationRequest } from ''

// TODO: Update the object below with actual values
const example = {
  "description": Extra time after stop,
  "settings": null,
  "routes": null,
} satisfies RouteOptimizationContinueOptimizationRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationContinueOptimizationRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


