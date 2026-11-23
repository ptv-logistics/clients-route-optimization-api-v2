
# RouteOptimizationTaskProperties

Describes a task of an order.

## Properties

Name | Type
------------ | -------------
`locationId` | string
`timeSlotIds` | Array&lt;string&gt;
`duration` | number
`categories` | Array&lt;string&gt;

## Example

```typescript
import type { RouteOptimizationTaskProperties } from ''

// TODO: Update the object below with actual values
const example = {
  "locationId": LOCATION-123,
  "timeSlotIds": ["MORNING","NOON"],
  "duration": 1800,
  "categories": ["GHENT","FORK_LIFT_NEEDED"],
} satisfies RouteOptimizationTaskProperties

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationTaskProperties
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


