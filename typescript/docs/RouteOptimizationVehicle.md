
# RouteOptimizationVehicle

A vehicle that can be used to schedule routes. The optimization can only assign a single route to a vehicle while respecting the properties and constraints of the vehicle.

## Properties

Name | Type
------------ | -------------
`id` | string
`start` | [RouteOptimizationVehicleStart](RouteOptimizationVehicleStart.md)
`end` | [RouteOptimizationVehicleEnd](RouteOptimizationVehicleEnd.md)
`routing` | [RouteOptimizationVehicleRouting](RouteOptimizationVehicleRouting.md)
`battery` | [RouteOptimizationVehicleBattery](RouteOptimizationVehicleBattery.md)
`requiredResourceCategories` | Array&lt;string&gt;
`costs` | [RouteOptimizationVehicleCosts](RouteOptimizationVehicleCosts.md)
`preferences` | [RouteOptimizationVehiclePreferences](RouteOptimizationVehiclePreferences.md)
`breaks` | [RouteOptimizationBreakSettings](RouteOptimizationBreakSettings.md)
`compartments` | [Array&lt;RouteOptimizationCompartment&gt;](RouteOptimizationCompartment.md)
`constraints` | [RouteOptimizationVehicleConstraints](RouteOptimizationVehicleConstraints.md)
`categories` | Array&lt;string&gt;
`annotations` | [Array&lt;RouteOptimizationAnnotation&gt;](RouteOptimizationAnnotation.md)

## Example

```typescript
import type { RouteOptimizationVehicle } from ''

// TODO: Update the object below with actual values
const example = {
  "id": VEHICLE-123,
  "start": null,
  "end": null,
  "routing": null,
  "battery": null,
  "requiredResourceCategories": ["DRIVER"],
  "costs": null,
  "preferences": null,
  "breaks": null,
  "compartments": null,
  "constraints": null,
  "categories": ["COOLING","SMALL_TRUCK","FORK_LIFT","SINGLE_COMPARTMENT"],
  "annotations": [{"key":"customerNumber","value":"C-10442"},{"key":"purchaseOrder","value":"PO-2026-0042"},{"key":"driverNote","value":"Ring twice, side entrance."}],
} satisfies RouteOptimizationVehicle

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationVehicle
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


