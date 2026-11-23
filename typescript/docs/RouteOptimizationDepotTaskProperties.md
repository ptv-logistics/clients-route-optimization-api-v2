
# RouteOptimizationDepotTaskProperties

Describes the pickup (resp. delivery) task of a delivery (resp. pickup) order that is executed at a depot.

## Properties

Name | Type
------------ | -------------
`duration` | number
`categories` | Array&lt;string&gt;

## Example

```typescript
import type { RouteOptimizationDepotTaskProperties } from ''

// TODO: Update the object below with actual values
const example = {
  "duration": 16200,
  "categories": ["GHENT","FORK_LIFT_NEEDED"],
} satisfies RouteOptimizationDepotTaskProperties

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationDepotTaskProperties
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


