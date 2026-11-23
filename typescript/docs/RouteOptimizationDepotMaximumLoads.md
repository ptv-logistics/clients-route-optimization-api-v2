
# RouteOptimizationDepotMaximumLoads

Specifies the maximum loads that can be either picked up from or delivered to this depot.

## Properties

Name | Type
------------ | -------------
`inbound` | [Array&lt;RouteOptimizationLoad&gt;](RouteOptimizationLoad.md)
`outbound` | [Array&lt;RouteOptimizationLoad&gt;](RouteOptimizationLoad.md)

## Example

```typescript
import type { RouteOptimizationDepotMaximumLoads } from ''

// TODO: Update the object below with actual values
const example = {
  "inbound": null,
  "outbound": null,
} satisfies RouteOptimizationDepotMaximumLoads

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationDepotMaximumLoads
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


