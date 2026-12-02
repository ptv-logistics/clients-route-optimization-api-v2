
# RouteOptimizationTractor

The motorized unit of the resource. Required on every resource when `vehicles` are omitted or empty; must be omitted when `vehicles` are provided.

## Properties

Name | Type
------------ | -------------
`routing` | [RouteOptimizationTractorRouting](RouteOptimizationTractorRouting.md)
`battery` | [RouteOptimizationTractorBattery](RouteOptimizationTractorBattery.md)

## Example

```typescript
import type { RouteOptimizationTractor } from ''

// TODO: Update the object below with actual values
const example = {
  "routing": null,
  "battery": null,
} satisfies RouteOptimizationTractor

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationTractor
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


