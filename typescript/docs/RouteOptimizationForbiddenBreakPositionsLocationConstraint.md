
# RouteOptimizationForbiddenBreakPositionsLocationConstraint

Constrains breaks from being scheduled between locations belonging to certain categories on a route.

## Properties

Name | Type
------------ | -------------
`previousLocationCategory` | string
`nextLocationCategory` | string
`vehicleCategory` | string
`resourceCategory` | string

## Example

```typescript
import type { RouteOptimizationForbiddenBreakPositionsLocationConstraint } from ''

// TODO: Update the object below with actual values
const example = {
  "previousLocationCategory": CUSTOMER,
  "nextLocationCategory": CUSTOMER,
  "vehicleCategory": SMALL_TRUCK,
  "resourceCategory": HAZMAT_LICENSE,
} satisfies RouteOptimizationForbiddenBreakPositionsLocationConstraint

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationForbiddenBreakPositionsLocationConstraint
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


