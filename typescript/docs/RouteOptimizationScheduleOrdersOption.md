
# RouteOptimizationScheduleOrdersOption

A single way of scheduling the requested orders into the routes of the optimization. Each option is stored as a separate revision of the optimization. Its `routes` only list the routes affected by the requested orders, while its `metrics` and `violations` describe the complete revision, so they may reflect routes not listed here.  To apply an option, pass its `revisionId` to the *setCurrentRevision* endpoint. That revision then becomes the current revision of the optimization and that endpoint returns its result. Until an option is applied its revision is not listed by the *listRevisions* endpoint, and options are retained for a limited time only, after which they can no longer be applied.

## Properties

Name | Type
------------ | -------------
`revisionId` | string
`parentRevisionId` | string
`routes` | [Array&lt;RouteOptimizationRoute&gt;](RouteOptimizationRoute.md)
`violations` | [Array&lt;RouteOptimizationViolation&gt;](RouteOptimizationViolation.md)
`metrics` | [RouteOptimizationMetrics](RouteOptimizationMetrics.md)

## Example

```typescript
import type { RouteOptimizationScheduleOrdersOption } from ''

// TODO: Update the object below with actual values
const example = {
  "revisionId": acde070d-8c4c-4f0d-9d8a-162843c10333,
  "parentRevisionId": acde070d-8c4c-4f0d-9d8a-162843c10333,
  "routes": null,
  "violations": null,
  "metrics": null,
} satisfies RouteOptimizationScheduleOrdersOption

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationScheduleOrdersOption
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


