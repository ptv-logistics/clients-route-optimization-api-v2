
# RouteOptimizationTask

A description of a task that is scheduled for execution on a route.

## Properties

Name | Type
------------ | -------------
`orderId` | string
`type` | [RouteOptimizationTaskType](RouteOptimizationTaskType.md)
`start` | Date
`duration` | number
`end` | Date
`compartmentId` | string
`depotId` | string

## Example

```typescript
import type { RouteOptimizationTask } from ''

// TODO: Update the object below with actual values
const example = {
  "orderId": ORDER-123,
  "type": null,
  "start": 2023-10-03T13:30Z,
  "duration": 1800,
  "end": 2023-10-03T14:00Z,
  "compartmentId": FROZEN,
  "depotId": DEPOT-123,
} satisfies RouteOptimizationTask

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationTask
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


