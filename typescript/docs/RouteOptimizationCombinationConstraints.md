
# RouteOptimizationCombinationConstraints

Describes constraints on combinations of entities (e.g. orders, vehicles or depots).

## Properties

Name | Type
------------ | -------------
`orderCompartment` | [Array&lt;RouteOptimizationOrderCompartmentCombinationConstraint&gt;](RouteOptimizationOrderCompartmentCombinationConstraint.md)
`orderVehicle` | [Array&lt;RouteOptimizationOrderVehicleCombinationConstraint&gt;](RouteOptimizationOrderVehicleCombinationConstraint.md)
`orderDepot` | [Array&lt;RouteOptimizationOrderDepotCombinationConstraint&gt;](RouteOptimizationOrderDepotCombinationConstraint.md)
`orderResource` | [Array&lt;RouteOptimizationOrderResourceCombinationConstraint&gt;](RouteOptimizationOrderResourceCombinationConstraint.md)
`depotVehicle` | [Array&lt;RouteOptimizationDepotVehicleCombinationConstraint&gt;](RouteOptimizationDepotVehicleCombinationConstraint.md)
`depotResource` | [Array&lt;RouteOptimizationDepotResourceCombinationConstraint&gt;](RouteOptimizationDepotResourceCombinationConstraint.md)
`resourceVehicle` | [Array&lt;RouteOptimizationResourceVehicleCombinationConstraint&gt;](RouteOptimizationResourceVehicleCombinationConstraint.md)
`resourceChargingStation` | [Array&lt;RouteOptimizationResourceChargingStationCombinationConstraint&gt;](RouteOptimizationResourceChargingStationCombinationConstraint.md)
`vehicleChargingStation` | [Array&lt;RouteOptimizationVehicleChargingStationCombinationConstraint&gt;](RouteOptimizationVehicleChargingStationCombinationConstraint.md)

## Example

```typescript
import type { RouteOptimizationCombinationConstraints } from ''

// TODO: Update the object below with actual values
const example = {
  "orderCompartment": null,
  "orderVehicle": null,
  "orderDepot": null,
  "orderResource": null,
  "depotVehicle": null,
  "depotResource": null,
  "resourceVehicle": null,
  "resourceChargingStation": null,
  "vehicleChargingStation": null,
} satisfies RouteOptimizationCombinationConstraints

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationCombinationConstraints
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


