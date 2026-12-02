
# RouteOptimizationTrailer

The load-carrying unit of the resource. Required on every resource when `vehicles` are omitted or empty; must be omitted when `vehicles` are provided.

## Properties

Name | Type
------------ | -------------
`compartments` | [Array&lt;RouteOptimizationTrailerCompartment&gt;](RouteOptimizationTrailerCompartment.md)
`maximumLoads` | [Array&lt;RouteOptimizationLoad&gt;](RouteOptimizationLoad.md)

## Example

```typescript
import type { RouteOptimizationTrailer } from ''

// TODO: Update the object below with actual values
const example = {
  "compartments": null,
  "maximumLoads": null,
} satisfies RouteOptimizationTrailer

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationTrailer
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


