
# RouteOptimizationDriverShiftEnd

Describes the end of the route scheduled in this shift.

## Properties

Name | Type
------------ | -------------
`locationId` | string
`latestEndTime` | Date
`duration` | number

## Example

```typescript
import type { RouteOptimizationDriverShiftEnd } from ''

// TODO: Update the object below with actual values
const example = {
  "locationId": BRUSSELS,
  "latestEndTime": 2023-10-03T16:00Z,
  "duration": 1800,
} satisfies RouteOptimizationDriverShiftEnd

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationDriverShiftEnd
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


