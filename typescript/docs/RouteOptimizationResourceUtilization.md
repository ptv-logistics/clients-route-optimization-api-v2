
# RouteOptimizationResourceUtilization

Indicates how much the resource constraints affect route optimization potential.

## Properties

Name | Type
------------ | -------------
`totalRouteDuration` | number
`vehicles` | number
`routes` | number

## Example

```typescript
import type { RouteOptimizationResourceUtilization } from ''

// TODO: Update the object below with actual values
const example = {
  "totalRouteDuration": null,
  "vehicles": null,
  "routes": null,
} satisfies RouteOptimizationResourceUtilization

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationResourceUtilization
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


