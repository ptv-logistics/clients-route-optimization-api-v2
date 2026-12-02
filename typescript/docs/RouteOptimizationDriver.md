
# RouteOptimizationDriver

The driver of a resource: the person driving its routes. Required on every resource when `vehicles` are omitted or empty; must be omitted when `vehicles` are provided.

## Properties

Name | Type
------------ | -------------
`shifts` | [Array&lt;RouteOptimizationDriverShift&gt;](RouteOptimizationDriverShift.md)
`breaks` | [RouteOptimizationBreakSettings](RouteOptimizationBreakSettings.md)
`preferences` | [RouteOptimizationDriverPreferences](RouteOptimizationDriverPreferences.md)

## Example

```typescript
import type { RouteOptimizationDriver } from ''

// TODO: Update the object below with actual values
const example = {
  "shifts": null,
  "breaks": null,
  "preferences": null,
} satisfies RouteOptimizationDriver

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationDriver
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


