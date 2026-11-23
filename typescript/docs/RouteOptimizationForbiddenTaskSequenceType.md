
# RouteOptimizationForbiddenTaskSequenceType

Determines in which cases the sequence is forbidden. * `NOT_IMMEDIATELY_BEFORE` - The task immediately before a task belonging to the second category must not belong to the first category. * `NOT_BEFORE` - Tasks from the first category cannot be executed before a task from the second category, regardless of whether there are other tasks in between.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { RouteOptimizationForbiddenTaskSequenceType } from ''

// TODO: Update the object below with actual values
const example = {
} satisfies RouteOptimizationForbiddenTaskSequenceType

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationForbiddenTaskSequenceType
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


