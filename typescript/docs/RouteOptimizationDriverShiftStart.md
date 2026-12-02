
# RouteOptimizationDriverShiftStart

Describes the start of the route scheduled in this shift.

## Properties

Name | Type
------------ | -------------
`locationId` | string
`earliestStartTime` | Date
`latestStartTime` | Date
`duration` | number

## Example

```typescript
import type { RouteOptimizationDriverShiftStart } from ''

// TODO: Update the object below with actual values
const example = {
  "locationId": GHENT,
  "earliestStartTime": 2023-10-03T06:00Z,
  "latestStartTime": 2023-10-03T08:00Z,
  "duration": 1800,
} satisfies RouteOptimizationDriverShiftStart

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationDriverShiftStart
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


