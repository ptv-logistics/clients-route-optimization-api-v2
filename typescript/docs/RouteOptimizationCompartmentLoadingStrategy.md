
# RouteOptimizationCompartmentLoadingStrategy

Describes the strategy for loading and unloading orders in the compartment. * `NONE` - There is no restriction on the sequence of loading or unloading. * `LAST_IN_FIRST_OUT` - The last order loaded must be the first to be unloaded.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { RouteOptimizationCompartmentLoadingStrategy } from ''

// TODO: Update the object below with actual values
const example = {
} satisfies RouteOptimizationCompartmentLoadingStrategy

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationCompartmentLoadingStrategy
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


