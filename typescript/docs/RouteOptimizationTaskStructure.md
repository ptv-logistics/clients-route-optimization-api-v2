
# RouteOptimizationTaskStructure

All necessary details of a task required to reconstruct its route.

## Properties

Name | Type
------------ | -------------
`start` | Date
`orderId` | string
`type` | [RouteOptimizationTaskType](RouteOptimizationTaskType.md)
`timeSlotId` | string
`depotId` | string
`compartmentId` | string

## Example

```typescript
import type { RouteOptimizationTaskStructure } from ''

// TODO: Update the object below with actual values
const example = {
  "start": 2023-10-03T11:00Z,
  "orderId": ORDER-123,
  "type": null,
  "timeSlotId": NOON,
  "depotId": DEPOT-123,
  "compartmentId": FROZEN,
} satisfies RouteOptimizationTaskStructure

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationTaskStructure
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


