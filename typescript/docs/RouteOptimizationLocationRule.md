
# RouteOptimizationLocationRule

A rule that conditionally modifies location properties.

## Properties

Name | Type
------------ | -------------
`conditions` | [Array&lt;RouteOptimizationLocationRuleCondition&gt;](RouteOptimizationLocationRuleCondition.md)
`preparationDuration` | [RouteOptimizationDurationModifier](RouteOptimizationDurationModifier.md)

## Example

```typescript
import type { RouteOptimizationLocationRule } from ''

// TODO: Update the object below with actual values
const example = {
  "conditions": null,
  "preparationDuration": null,
} satisfies RouteOptimizationLocationRule

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationLocationRule
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


