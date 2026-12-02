
# RouteOptimizationTimeSlotRuleCondition

A condition used to select which time slots should be modified by a rule. A condition is met if all its properties are matched.

## Properties

Name | Type
------------ | -------------
`timeSlotCategory` | string
`vehicleCategory` | string
`resourceCategory` | string
`appointmentPosition` | [RouteOptimizationAppointmentPositionCondition](RouteOptimizationAppointmentPositionCondition.md)

## Example

```typescript
import type { RouteOptimizationTimeSlotRuleCondition } from ''

// TODO: Update the object below with actual values
const example = {
  "timeSlotCategory": null,
  "vehicleCategory": null,
  "resourceCategory": HAZMAT_LICENSE,
  "appointmentPosition": null,
} satisfies RouteOptimizationTimeSlotRuleCondition

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationTimeSlotRuleCondition
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


