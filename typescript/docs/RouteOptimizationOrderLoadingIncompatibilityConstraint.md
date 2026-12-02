
# RouteOptimizationOrderLoadingIncompatibilityConstraint

Describes a constraint where orders are forbidden to be loaded or unloaded while other orders are loaded in the vehicle or, on a route without a vehicle, in the resource\'s trailer. When compartments are specified, the constraint applies to each compartment separately; otherwise it applies to the vehicle as a whole. A trailer always has compartments, so on a route without a vehicle the constraint always applies to each compartment separately.

## Properties

Name | Type
------------ | -------------
`loadedOrderCategory` | string
`forbiddenOrderCategory` | string
`vehicleCategory` | string
`resourceCategory` | string

## Example

```typescript
import type { RouteOptimizationOrderLoadingIncompatibilityConstraint } from ''

// TODO: Update the object below with actual values
const example = {
  "loadedOrderCategory": SMALL_BOX,
  "forbiddenOrderCategory": BIG_BOX,
  "vehicleCategory": SINGLE_COMPARTMENT,
  "resourceCategory": HAZMAT_LICENSE,
} satisfies RouteOptimizationOrderLoadingIncompatibilityConstraint

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOrderLoadingIncompatibilityConstraint
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


