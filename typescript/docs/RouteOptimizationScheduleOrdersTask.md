
# RouteOptimizationScheduleOrdersTask

The task of an order whose placement is controlled by this request. Provide exactly one task per order; when the order has both a pickup and a delivery, either of them may be chosen. The positions and grouping constraints apply to the chosen task, while the remaining tasks of the order are inserted automatically at a suitable position.  The order must exist in the current result of the optimization, and the `type` must identify a task that exists for it: `SERVICE` for a service order, `DELIVERY` for an order that is already loaded, and either `PICKUP` or `DELIVERY` for any other order.

## Properties

Name | Type
------------ | -------------
`orderId` | string
`type` | [RouteOptimizationTaskType](RouteOptimizationTaskType.md)

## Example

```typescript
import type { RouteOptimizationScheduleOrdersTask } from ''

// TODO: Update the object below with actual values
const example = {
  "orderId": ORDER-123,
  "type": null,
} satisfies RouteOptimizationScheduleOrdersTask

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationScheduleOrdersTask
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


