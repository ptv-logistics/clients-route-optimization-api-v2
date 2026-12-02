
# RouteOptimizationDriverRoutePreferences

Defines the preferences that apply to each individual route the driver is assigned to.

## Properties

Name | Type
------------ | -------------
`compactness` | number
`duration` | [RouteOptimizationRouteDurationPreference](RouteOptimizationRouteDurationPreference.md)

## Example

```typescript
import type { RouteOptimizationDriverRoutePreferences } from ''

// TODO: Update the object below with actual values
const example = {
  "compactness": 0.5,
  "duration": null,
} satisfies RouteOptimizationDriverRoutePreferences

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationDriverRoutePreferences
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


