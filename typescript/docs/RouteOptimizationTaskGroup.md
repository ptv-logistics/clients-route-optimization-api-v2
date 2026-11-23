
# RouteOptimizationTaskGroup

A group of tasks identified by a category. Tasks belonging to the same task group must be scheduled on the same route, or consecutively if they are on the same route, depending on the constraints defined in the task group.

## Properties

Name | Type
------------ | -------------
`taskCategory` | string
`constraint` | [RouteOptimizationTaskGroupConstraint](RouteOptimizationTaskGroupConstraint.md)

## Example

```typescript
import type { RouteOptimizationTaskGroup } from ''

// TODO: Update the object below with actual values
const example = {
  "taskCategory": SESAME_STREET,
  "constraint": null,
} satisfies RouteOptimizationTaskGroup

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationTaskGroup
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


