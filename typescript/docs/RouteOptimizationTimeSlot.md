
# RouteOptimizationTimeSlot

Describes a possibility to schedule an appointment to execute tasks at a location.

## Properties

Name | Type
------------ | -------------
`id` | string
`earliestStart` | Date
`latestStart` | Date
`latestEnd` | Date
`maximumAppointments` | number
`costPerAppointment` | number
`preparationDuration` | number
`categories` | Array&lt;string&gt;

## Example

```typescript
import type { RouteOptimizationTimeSlot } from ''

// TODO: Update the object below with actual values
const example = {
  "id": MORNING,
  "earliestStart": 2023-10-03T08:00Z,
  "latestStart": 2023-10-03T12:00Z,
  "latestEnd": 2023-10-03T18:00Z,
  "maximumAppointments": 40,
  "costPerAppointment": 12.5,
  "preparationDuration": 900,
  "categories": null,
} satisfies RouteOptimizationTimeSlot

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationTimeSlot
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


