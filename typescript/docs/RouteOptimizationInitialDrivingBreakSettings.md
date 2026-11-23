
# RouteOptimizationInitialDrivingBreakSettings

Overrides the driving break settings for the first driving period after the route start. This allows specifying a shorter remaining driving time and fewer remaining breaks when the driver has already been driving before the route begins. Note that the optimization will not consider the option to take a break before the route start, even if the route starts late.

## Properties

Name | Type
------------ | -------------
`maximumDrivingDuration` | number
`minimumBreakDurations` | Array&lt;number&gt;

## Example

```typescript
import type { RouteOptimizationInitialDrivingBreakSettings } from ''

// TODO: Update the object below with actual values
const example = {
  "maximumDrivingDuration": 8200,
  "minimumBreakDurations": [1800],
} satisfies RouteOptimizationInitialDrivingBreakSettings

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationInitialDrivingBreakSettings
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


