
# RouteOptimizationRouteEnd

Describes the end of a route.

## Properties

Name | Type
------------ | -------------
`locationId` | string
`approach` | [RouteOptimizationLeg](RouteOptimizationLeg.md)
`arrival` | Date
`duration` | number
`end` | Date

## Example

```typescript
import type { RouteOptimizationRouteEnd } from ''

// TODO: Update the object below with actual values
const example = {
  "locationId": BRUSSELS,
  "approach": null,
  "arrival": 2023-10-03T12:00Z,
  "duration": 1800,
  "end": 2023-10-03T12:30Z,
} satisfies RouteOptimizationRouteEnd

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationRouteEnd
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


