
# RouteOptimizationTimeSlotRule

A rule that conditionally modifies time slot properties.

## Properties

Name | Type
------------ | -------------
`conditions` | [Array&lt;RouteOptimizationTimeSlotRuleCondition&gt;](RouteOptimizationTimeSlotRuleCondition.md)
`preparationDuration` | [RouteOptimizationDurationModifier](RouteOptimizationDurationModifier.md)

## Example

```typescript
import type { RouteOptimizationTimeSlotRule } from ''

// TODO: Update the object below with actual values
const example = {
  "conditions": null,
  "preparationDuration": null,
} satisfies RouteOptimizationTimeSlotRule

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationTimeSlotRule
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


