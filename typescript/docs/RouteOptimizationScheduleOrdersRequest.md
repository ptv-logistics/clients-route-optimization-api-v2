
# RouteOptimizationScheduleOrdersRequest

A request to schedule a set of orders into the routes of the current result of an optimization.

## Properties

Name | Type
------------ | -------------
`description` | string
`settings` | [RouteOptimizationScheduleOrdersSettings](RouteOptimizationScheduleOrdersSettings.md)
`tasks` | [Array&lt;RouteOptimizationScheduleOrdersTask&gt;](RouteOptimizationScheduleOrdersTask.md)
`positions` | [Array&lt;RouteOptimizationScheduleOrdersPosition&gt;](RouteOptimizationScheduleOrdersPosition.md)
`grouping` | [Set&lt;RouteOptimizationScheduleOrdersGrouping&gt;](RouteOptimizationScheduleOrdersGrouping.md)

## Example

```typescript
import type { RouteOptimizationScheduleOrdersRequest } from ''

// TODO: Update the object below with actual values
const example = {
  "description": Urgent customer order,
  "settings": null,
  "tasks": null,
  "positions": null,
  "grouping": null,
} satisfies RouteOptimizationScheduleOrdersRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationScheduleOrdersRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


