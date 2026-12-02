
# RouteOptimizationTrafficMode

Defines the traffic situation that should be considered when calculating routes. * `CONSTANT` - Describes a situation where travel times stay the same, no matter the departure time. In this scenario, traffic conditions are assumed to be steady, unaffected by rush hours, events, or other temporary changes in congestion. * `AVERAGE` - Describes a situation where travel times fluctuate, depending on the departure time at a stop. In this scenario, a typical traffic situation for that time of day and day of week will be considered such as the rush-hour on Monday morning or light traffic on Saturday evening. `AVERAGE` traffic mode is only supported in some countries and for some routing profiles (see [Profiles and Countries](https://developer.myptv.com/en/documentation/route-optimization-optiflow-api/concepts/profiles-and-countries) for more information). The spherical distance between any two locations should be at most 650 kilometers when using the `AVERAGE` traffic mode. Moreover, the planning horizon for this combination of routing profile and traffic mode should be at most 2 days. The planning horizon is the difference between the maximum of the latest end time and the minimum of the earliest start time of the vehicles and shifts that can use this combination.

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { RouteOptimizationTrafficMode } from ''

// TODO: Update the object below with actual values
const example = {
} satisfies RouteOptimizationTrafficMode

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RouteOptimizationTrafficMode
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


