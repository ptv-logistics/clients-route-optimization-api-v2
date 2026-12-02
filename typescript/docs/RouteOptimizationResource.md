
# RouteOptimizationResource

A resource that can be assigned to routes. Resources are shared assets that cannot be used simultaneously on multiple routes. When the optimization schedules two routes that share a resource, they will be separated in time. When `vehicles` are provided, the resource is assigned to routes of the vehicles that require its category through their `requiredResourceCategories`. The resource must not define a `driver`, a `tractor` or a `trailer`. A route of a vehicle can have several resources assigned to it, and the availabilities, costs and constraints of each resource apply to that route separately. When `vehicles` are omitted or empty, the resource must define a `driver`, a `tractor` and a `trailer`, and every route is assigned exactly one resource. Important note: Resources count as separate assets in your license allocation. The total asset count for any optimization includes the number of distinct vehicles and resources that are assigned to a route, reflecting the additional resource dimension and optimization complexity introduced by this feature. To avoid unexpected license impact, this capability requires explicit feature flag activation before use.

## Properties

Name | Type
------------ | -------------
`id` | string
`driver` | [RouteOptimizationDriver](RouteOptimizationDriver.md)
`tractor` | [RouteOptimizationTractor](RouteOptimizationTractor.md)
`trailer` | [RouteOptimizationTrailer](RouteOptimizationTrailer.md)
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
  "driver": null,
  "tractor": null,
  "trailer": null,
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


