
# RouteOptimizationInitialWorkingBreakSettings

Overrides the working break settings for the first working period after the route start. This allows specifying a shorter remaining working time and fewer remaining breaks when the driver has already been working before the route begins. Note that the optimization will not consider the option to take a break before the route start, even if the route starts late.

## Properties

Name | Type
------------ | -------------
`maximumWorkingDuration` | number
`minimumBreakDurations` | Array&lt;number&gt;

## Example

```typescript
import type { RouteOptimizationInitialWorkingBreakSettings } from ''

// TODO: Update the object below with actual values
const example = {
  "maximumWorkingDuration": 10600,
  "minimumBreakDurations": [1800],
} satisfies RouteOptimizationInitialWorkingBreakSettings

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationInitialWorkingBreakSettings
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


