
# RouteOptimizationDrivingBreakSettings

Restricts how long the driver may drive without taking a break of at least the specified duration(s). Either a minimum break duration or a list of minimum break durations should be provided.

## Properties

Name | Type
------------ | -------------
`maximumDrivingDuration` | number
`minimumBreakDuration` | number
`minimumBreakDurations` | Array&lt;number&gt;
`initial` | [RouteOptimizationInitialDrivingBreakSettings](RouteOptimizationInitialDrivingBreakSettings.md)

## Example

```typescript
import type { RouteOptimizationDrivingBreakSettings } from ''

// TODO: Update the object below with actual values
const example = {
  "maximumDrivingDuration": 16200,
  "minimumBreakDuration": 2700,
  "minimumBreakDurations": [900,1800],
  "initial": null,
} satisfies RouteOptimizationDrivingBreakSettings

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationDrivingBreakSettings
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


