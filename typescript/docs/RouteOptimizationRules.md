
# RouteOptimizationRules

Rules that conditionally modify properties.

## Properties

Name | Type
------------ | -------------
`locations` | [Array&lt;RouteOptimizationLocationRule&gt;](RouteOptimizationLocationRule.md)
`tasks` | [Array&lt;RouteOptimizationTaskRule&gt;](RouteOptimizationTaskRule.md)
`timeSlots` | [Array&lt;RouteOptimizationTimeSlotRule&gt;](RouteOptimizationTimeSlotRule.md)

## Example

```typescript
import type { RouteOptimizationRules } from ''

// TODO: Update the object below with actual values
const example = {
  "locations": null,
  "tasks": null,
  "timeSlots": null,
} satisfies RouteOptimizationRules

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationRules
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


