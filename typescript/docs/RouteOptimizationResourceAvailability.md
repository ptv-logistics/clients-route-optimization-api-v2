
# RouteOptimizationResourceAvailability

Defines when the resource is available and can be assigned to routes. The provided availabilities may not overlap in time. When no availabilities are specified, the resource is assumed to be always available.

## Properties

Name | Type
------------ | -------------
`id` | string
`earliestStart` | Date
`latestEnd` | Date

## Example

```typescript
import type { RouteOptimizationResourceAvailability } from ''

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "earliestStart": 2023-10-03T08:00Z,
  "latestEnd": 2023-10-03T08:00Z,
} satisfies RouteOptimizationResourceAvailability

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationResourceAvailability
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


