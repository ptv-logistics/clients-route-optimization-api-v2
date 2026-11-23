
# RouteOptimizationResource

A resource that can be assigned to routes. Resources are shared assets that cannot be used simultaneously on multiple routes. When the optimization schedules two routes that share a resource, they will be separated in time. Important note: Used resources count as separate assets in your license allocation. The total asset count for any optimization includes the sum of vehicles and distinct shared resources, reflecting the additional resource dimension and optimisation complexity introduced by this feature. To avoid unexpected license impact, this capability requires explicit feature flag activation before use.

## Properties

Name | Type
------------ | -------------
`id` | string
`minimumBufferDuration` | number
`availabilities` | [Array&lt;RouteOptimizationResourceAvailability&gt;](RouteOptimizationResourceAvailability.md)
`constraints` | [RouteOptimizationResourceConstraints](RouteOptimizationResourceConstraints.md)
`costs` | [RouteOptimizationResourceCosts](RouteOptimizationResourceCosts.md)
`categories` | Array&lt;string&gt;
`annotations` | [Array&lt;RouteOptimizationAnnotation&gt;](RouteOptimizationAnnotation.md)

## Example

```typescript
import type { RouteOptimizationResource } from ''

// TODO: Update the object below with actual values
const example = {
  "id": DRIVER-X,
  "minimumBufferDuration": 3600,
  "availabilities": null,
  "constraints": null,
  "costs": null,
  "categories": null,
  "annotations": [{"key":"customerNumber","value":"C-10442"},{"key":"purchaseOrder","value":"PO-2026-0042"},{"key":"driverNote","value":"Ring twice, side entrance."}],
} satisfies RouteOptimizationResource

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationResource
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


