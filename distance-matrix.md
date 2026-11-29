---
title: "Distance Matrix"
description: "Use Route Distance Matrix to store distance and duration values used by route planning and charge allocation."
---

# Distance Matrix

Shipper TMS can store distance and duration values so route calculations and charge allocation can reuse known results.

Use distance records when you need:

- stable distance values for repeated lanes,
- faster planning for frequent routes,
- auditable distance and duration values,
- distance-based cost allocation.

## Route Distance Matrix

Use **Route Distance Matrix** for both manual and calculated point-to-point distance and duration values. Open it from the **Distance Matrix** action on a Map Location card or search for **Route Distance Matrix**.

1. Create or open a record.
2. Confirm the origin and destination map locations.
3. Confirm the mode of transport, map provider, and route profile signature.
4. Choose **Update Distance and Duration** when the selected provider should recalculate the value.
5. Review the returned distance and duration.

The record can store:

- map provider,
- route profile signature,
- distance,
- duration.

This matters when Azure Maps routing profiles are used, because vehicle restrictions can change the route.

## Distance units and precision

The editable **Distance** is expressed in the **Distance Unit of Measure** shown on the page. You can enter a fractional value, such as `0.5` when the base distance unit is KM. Editing it makes the value a manual distance.

Internally, current route distances are stored as decimal metres. Provider results, route calculations, Carrier Selection, and distance-based optimization use that value without rounding to a whole base unit. Changing M to KM does not change the stored physical distance: `500 m` becomes `0.5 km`, not zero or one kilometre.

Distance rates are converted inversely when the base distance unit changes. For example, `500 m x 0.002/m` and `0.5 km x 2/km` both produce an amount of `1`. Existing monetary amounts are not recalculated by the unit change.

**Precise Distance Available** identifies a provider result stored in metres or an accepted manual value. The old whole-unit Distance field and integer AL APIs remain available for compatibility; their rounded values are not used by the new internal calculation path.

### Existing cache after an update

- Older **calculated** records remain visible but are not treated as precise distances. The next precise point-to-point request refreshes a missing precise result using the selected provider. Older rounded records are not averaged with new precise results.
- Older **manual** values are accepted as entered in the current base unit, including zero, and converted to metres. They are not blocked for confirmation or replaced by a provider during this conversion.
- Upgrade does not make provider requests. Missing authorization, an unsupported precise-distance provider, or a failed refresh produces an explicit error when a precise calculation needs that result.
- Fractions already lost before the update cannot be reconstructed from the old number. Review manual values if their original distance is in doubt. Refresh affected open routes explicitly; the update does not rewrite financial history or automatically recalculate existing charges.

## Legacy Distance Matrix

The previous **Distance Matrix** page and table are obsolete. Current route calculations do not read or write them. They remain in the extension during the compatibility period so older company data can be migrated and dependent extensions can move to **Route Distance Matrix**. Do not create or maintain new distance values in the legacy page.

## Manual versus calculated values

| Type of value | When to use it | How to maintain it |
|---|---|---|
| Manual distance or duration | Your company uses contracted, audited, or legally agreed lane values | Enter and review the value directly, then avoid recalculating unless the lane policy changes |
| Calculated distance or duration | You want the map provider to return current route distance and travel time | Choose **Update Distance and Duration** or run the route calculation from a request or order |
| Route-profile-specific value | The route depends on vehicle dimensions, weight, hazardous load, or avoid settings | Recalculate after changing the vehicle routing profile, map provider, or stop sequence |

## Zero-distance routes

A precise Route Distance Matrix entry with **Distance = 0** is a valid resolved result. This occurs when two different Map Location codes have exactly the same valid GPS coordinates, when the map provider returns a successful zero-length route, or when a manual zero is entered.

Shipper TMS distinguishes a resolved zero-distance route from an unavailable or legacy calculated result. Valid zero-distance entries are retained and can be used by route optimization. The two Map Location codes and their business actions remain separate stops.

A short positive route no longer becomes zero in internal calculations: `400 m` remains `0.4 km`. A legacy integer API can still return a rounded zero for that route.

## When to update distances

Update distances after you change:

- map provider,
- map provider key or geo scope,
- map location coordinates,
- vehicle routing profile,
- route stop sequence,
- road restrictions that affect truck routing.

Do not recalculate a manually maintained record unless the manual value is intentionally being replaced by provider-calculated data.

## Where distance values are used

Distance and duration can affect:

- Transport Request distance calculation,
- Transport Order route calculation,
- Carrier Selection,
- Transport Charge allocation by distance,
- planning views that show route timing.

## Related

- [Map Providers](mapproviders.md)
- [Map Locations](maplocation.md)
- [Vehicle Routing Profiles](vehicle-routing-profiles.md)
- [Carrier Selection](carrierselection.md)
- [Transport Charges](transport-charges.md)
