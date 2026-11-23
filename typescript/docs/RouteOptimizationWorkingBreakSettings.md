
# RouteOptimizationWorkingBreakSettings

Restricts how long the driver may work without taking a break of at least the specified duration(s). All the time spent during a route is considered working time except for break time. Either a minimum break duration or a list of minimum break durations should be provided.

## Properties

Name | Type
------------ | -------------
`maximumWorkingDuration` | number
`minimumBreakDuration` | number
`minimumBreakDurations` | Array&lt;number&gt;
`initial` | [RouteOptimizationInitialWorkingBreakSettings](RouteOptimizationInitialWorkingBreakSettings.md)

## Example

```typescript
import type { RouteOptimizationWorkingBreakSettings } from ''

// TODO: Update the object below with actual values
const example = {
  "maximumWorkingDuration": 21600,
  "minimumBreakDuration": 1800,
  "minimumBreakDurations": [900,1800],
  "initial": null,
} satisfies RouteOptimizationWorkingBreakSettings

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationWorkingBreakSettings
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


