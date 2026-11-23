
# RouteOptimizationBreak

A break scheduled in a route according to the break settings.

## Properties

Name | Type
------------ | -------------
`start` | Date
`duration` | number
`end` | Date

## Example

```typescript
import type { RouteOptimizationBreak } from ''

// TODO: Update the object below with actual values
const example = {
  "start": 2023-10-03T11:00Z,
  "duration": 1800,
  "end": 2023-10-03T11:30Z,
} satisfies RouteOptimizationBreak

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationBreak
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


