
# RouteOptimizationRouteDurations

Metrics providing insights into the durations of a route.

## Properties

Name | Type
------------ | -------------
`total` | number
`start` | number
`end` | number
`driving` | number
`waiting` | number
`breaks` | number
`charging` | number
`locationPreparation` | number
`appointmentPreparation` | number
`tasks` | number

## Example

```typescript
import type { RouteOptimizationRouteDurations } from ''

// TODO: Update the object below with actual values
const example = {
  "total": 25973,
  "start": 25973,
  "end": 25973,
  "driving": 25973,
  "waiting": 25973,
  "breaks": 25973,
  "charging": 25973,
  "locationPreparation": 25973,
  "appointmentPreparation": 25973,
  "tasks": 25973,
} satisfies RouteOptimizationRouteDurations

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationRouteDurations
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


