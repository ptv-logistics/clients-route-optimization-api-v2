
# RouteOptimizationAssignedResource

A resource assigned to one or more routes.

## Properties

Name | Type
------------ | -------------
`id` | string
`vehicles` | Array&lt;string&gt;
`routeIds` | Array&lt;string&gt;
`totalRouteDistance` | number
`totalRouteDuration` | number
`costs` | [RouteOptimizationAssignedResourceCosts](RouteOptimizationAssignedResourceCosts.md)
`utilization` | [RouteOptimizationResourceUtilization](RouteOptimizationResourceUtilization.md)

## Example

```typescript
import type { RouteOptimizationAssignedResource } from ''

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "vehicles": null,
  "routeIds": null,
  "totalRouteDistance": 45678901,
  "totalRouteDuration": 45678901,
  "costs": null,
  "utilization": null,
} satisfies RouteOptimizationAssignedResource

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationAssignedResource
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


