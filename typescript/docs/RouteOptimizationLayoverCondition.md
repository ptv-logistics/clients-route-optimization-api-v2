
# RouteOptimizationLayoverCondition

Defines whether the location can be used for a layover. A layover is the transition between two consecutive routes that share the same resources at one location: the first route ends at that location and the next route starts there, instead of each returning to and leaving from its own end and start location. * `WITHOUT_ORDERS` - Two consecutive routes that share the same resources can use this location for a layover when no orders are present in the vehicle or trailer. In this case, the first route ends at this location and the next route begins here. * `DISALLOW` - This location cannot be used for a layover. At most 100 locations can be used for a layover.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { RouteOptimizationLayoverCondition } from ''

// TODO: Update the object below with actual values
const example = {
} satisfies RouteOptimizationLayoverCondition

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationLayoverCondition
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


