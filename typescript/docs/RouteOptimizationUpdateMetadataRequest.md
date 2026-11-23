
# RouteOptimizationUpdateMetadataRequest

The metadata of the optimization that should be updated. If values are omitted, they remain unchanged.

## Properties

Name | Type
------------ | -------------
`name` | string
`tags` | Array&lt;string&gt;
`priority` | number
`deletion` | Date
`annotations` | [Array&lt;RouteOptimizationAnnotation&gt;](RouteOptimizationAnnotation.md)

## Example

```typescript
import type { RouteOptimizationUpdateMetadataRequest } from ''

// TODO: Update the object below with actual values
const example = {
  "name": null,
  "tags": null,
  "priority": null,
  "deletion": 2023-10-03T12:30Z,
  "annotations": null,
} satisfies RouteOptimizationUpdateMetadataRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationUpdateMetadataRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


