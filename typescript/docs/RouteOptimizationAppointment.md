
# RouteOptimizationAppointment

A collection of consecutive tasks that are allocated to a time slot.

## Properties

Name | Type
------------ | -------------
`timeSlotId` | string
`waitingDuration` | number
`start` | Date
`preparationDuration` | number
`tasks` | [Array&lt;RouteOptimizationTask&gt;](RouteOptimizationTask.md)
`end` | Date

## Example

```typescript
import type { RouteOptimizationAppointment } from ''

// TODO: Update the object below with actual values
const example = {
  "timeSlotId": NOON,
  "waitingDuration": 0,
  "start": 2023-10-03T12:00Z,
  "preparationDuration": 1800,
  "tasks": null,
  "end": 2023-10-03T13:00Z,
} satisfies RouteOptimizationAppointment

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationAppointment
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


