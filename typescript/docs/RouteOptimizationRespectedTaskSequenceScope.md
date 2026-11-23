
# RouteOptimizationRespectedTaskSequenceScope

Defines the context in which the respected task sequence must be enforced. * `ROUTE` - The sequence is enforced across the entire route; all tasks must follow the defined sequence from start to end. * `EMPTY_TO_EMPTY` - The sequence is enforced within each segment between two points where the vehicle is empty; all tasks in such a segment must follow the defined sequence.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { RouteOptimizationRespectedTaskSequenceScope } from ''

// TODO: Update the object below with actual values
const example = {
} satisfies RouteOptimizationRespectedTaskSequenceScope

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationRespectedTaskSequenceScope
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


