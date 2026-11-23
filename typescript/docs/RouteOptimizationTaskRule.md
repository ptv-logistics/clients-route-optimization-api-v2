
# RouteOptimizationTaskRule

A rule that conditionally modifies task properties.

## Properties

Name | Type
------------ | -------------
`conditions` | [Array&lt;RouteOptimizationTaskRuleCondition&gt;](RouteOptimizationTaskRuleCondition.md)
`duration` | [RouteOptimizationDurationModifier](RouteOptimizationDurationModifier.md)

## Example

```typescript
import type { RouteOptimizationTaskRule } from ''

// TODO: Update the object below with actual values
const example = {
  "conditions": null,
  "duration": null,
} satisfies RouteOptimizationTaskRule

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationTaskRule
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


