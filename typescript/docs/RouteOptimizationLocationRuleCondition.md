
# RouteOptimizationLocationRuleCondition

A condition used to select which locations should be modified by a rule. A condition is met if all its properties are matched.

## Properties

Name | Type
------------ | -------------
`locationCategory` | string
`previousLocationCategory` | string
`vehicleCategory` | string
`resourceCategory` | string

## Example

```typescript
import type { RouteOptimizationLocationRuleCondition } from ''

// TODO: Update the object below with actual values
const example = {
  "locationCategory": GERMANY,
  "previousLocationCategory": BELGIUM,
  "vehicleCategory": BIG_TRUCK,
  "resourceCategory": HAZMAT_LICENSE,
} satisfies RouteOptimizationLocationRuleCondition

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationLocationRuleCondition
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


