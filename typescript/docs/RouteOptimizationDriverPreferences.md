
# RouteOptimizationDriverPreferences

Defines preferences for the routes the driver is assigned to that are not reflected in the cost. These preferences guide the optimization process, which **may result in increased costs** as a tradeoff for meeting them.

## Properties

Name | Type
------------ | -------------
`route` | [RouteOptimizationDriverRoutePreferences](RouteOptimizationDriverRoutePreferences.md)

## Example

```typescript
import type { RouteOptimizationDriverPreferences } from ''

// TODO: Update the object below with actual values
const example = {
  "route": null,
} satisfies RouteOptimizationDriverPreferences

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationDriverPreferences
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


