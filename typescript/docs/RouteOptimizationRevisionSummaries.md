
# RouteOptimizationRevisionSummaries

A paginated list of revision summaries returned by the *listRevisions* operation, along with the current revision of the optimization. The current revision is always returned, regardless of the search criteria, and is also listed in `revisions` when it matches those criteria and falls on the requested page.

## Properties

Name | Type
------------ | -------------
`currentRevision` | [RouteOptimizationRevisionSummary](RouteOptimizationRevisionSummary.md)
`revisions` | [Array&lt;RouteOptimizationRevisionSummary&gt;](RouteOptimizationRevisionSummary.md)
`nextCursor` | string

## Example

```typescript
import type { RouteOptimizationRevisionSummaries } from ''

// TODO: Update the object below with actual values
const example = {
  "currentRevision": null,
  "revisions": null,
  "nextCursor": null,
} satisfies RouteOptimizationRevisionSummaries

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationRevisionSummaries
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


