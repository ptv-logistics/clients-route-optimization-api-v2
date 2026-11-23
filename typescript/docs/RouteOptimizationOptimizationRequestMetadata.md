
# RouteOptimizationOptimizationRequestMetadata

User-defined request metadata that does not influence the optimization but is returned in the result. When you update the metadata and then retrieve the request via `getOptimizationRequest`, you will see the updated values, not the original ones.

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
import type { RouteOptimizationOptimizationRequestMetadata } from ''

// TODO: Update the object below with actual values
const example = {
  "name": null,
  "tags": null,
  "priority": null,
  "deletion": 2023-10-03T12:30Z,
  "annotations": [{"key":"customerNumber","value":"C-10442"},{"key":"purchaseOrder","value":"PO-2026-0042"},{"key":"driverNote","value":"Ring twice, side entrance."}],
} satisfies RouteOptimizationOptimizationRequestMetadata

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationOptimizationRequestMetadata
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


