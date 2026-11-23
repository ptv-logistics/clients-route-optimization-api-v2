
# RouteOptimizationOptimizationResultMetadata

The result metadata which contains the user-defined request metadata.

## Properties

Name | Type
------------ | -------------
`name` | string
`tags` | Array&lt;string&gt;
`priority` | number
`created` | Date
`started` | Date
`finished` | Date
`deletion` | Date
`annotations` | [Array&lt;RouteOptimizationAnnotation&gt;](RouteOptimizationAnnotation.md)

## Example

```typescript
import type { RouteOptimizationOptimizationResultMetadata } from ''

// TODO: Update the object below with actual values
const example = {
  "name": null,
  "tags": null,
  "priority": null,
  "created": 2023-10-03T12:30Z,
  "started": 2023-10-03T12:30Z,
  "finished": 2023-10-03T12:30Z,
  "deletion": 2023-10-03T12:30Z,
  "annotations": null,
} satisfies RouteOptimizationOptimizationResultMetadata

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOptimizationResultMetadata
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


