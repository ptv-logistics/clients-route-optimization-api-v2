
# RouteOptimizationOptimizationSummaries

A paginated list of optimization summaries returned by the *listOptimization* operation.

## Properties

Name | Type
------------ | -------------
`optimizations` | [Array&lt;RouteOptimizationOptimizationSummary&gt;](RouteOptimizationOptimizationSummary.md)
`nextCursor` | string

## Example

```typescript
import type { RouteOptimizationOptimizationSummaries } from ''

// TODO: Update the object below with actual values
const example = {
  "optimizations": null,
  "nextCursor": null,
} satisfies RouteOptimizationOptimizationSummaries

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOptimizationSummaries
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


