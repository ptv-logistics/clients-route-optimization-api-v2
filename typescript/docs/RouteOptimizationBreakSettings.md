
# RouteOptimizationBreakSettings

Specifies when the driver must take a break during the route.

## Properties

Name | Type
------------ | -------------
`working` | [Array&lt;RouteOptimizationWorkingBreakSettings&gt;](RouteOptimizationWorkingBreakSettings.md)
`driving` | [Array&lt;RouteOptimizationDrivingBreakSettings&gt;](RouteOptimizationDrivingBreakSettings.md)

## Example

```typescript
import type { RouteOptimizationBreakSettings } from ''

// TODO: Update the object below with actual values
const example = {
  "working": null,
  "driving": null,
} satisfies RouteOptimizationBreakSettings

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationBreakSettings
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


