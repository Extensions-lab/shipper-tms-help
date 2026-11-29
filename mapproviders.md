---
title: "Map Providers"
description: "Choose and configure Google Maps or Azure Maps for geocoding, routing, and distance calculations in Shipper TMS."
---

# Map providers

Shipper TMS uses a map provider for:

- geocoding addresses,
- showing routes on a map,
- calculating distance and duration,
- route optimization,
- route-distance caching.

![Map Provider setup](resources/mapproviders/screenshot-map-provider-setup.png)

## How to work with map provider setup

1. Decide which provider your company will use.
2. Configure the provider account outside Business Central.
3. Open **Shipper TMS Setup**.
4. Select **Map Provider**.
5. Enter the required provider key.
6. Create or update [Map Locations](maplocation.md) so important stops have coordinates.
7. Test **Geocode address** on a Map Location.
8. Test **Show Route** or **Get Transport Time & Distance** from a Transport Request or Transport Order.
9. If using Azure Maps for truck-aware routing, configure [Vehicle Routing Profiles](vehicle-routing-profiles.md).

## Which provider should you choose

| Provider | Best when | Main limitation to check |
|---|---|---|
| **Google Maps** | You need standard address geocoding and road routing | Truck-specific routing fields are not used like Azure Maps routing profiles |
| **Azure Maps** | You need truck-aware routing with vehicle restrictions | Requires Azure Maps setup and vehicle routing profiles for truck constraints |

## Configure the provider in TMS

1. Open **Shipper TMS Setup**.
2. Go to **Map Provider Settings**.
3. Select **Map Provider**.
4. Enter the required key:
   - **Google Api Key**
   - or **Azure Maps Subscription Key**
5. For Azure Maps, select **Azure Maps Geo Scope** if your company needs a specific processing region.

## Security note

Map provider keys are secrets.

- Do not include API keys or subscription keys in screenshots.
- Mask keys before sharing setup screenshots with support or consultants.
- Rotate keys according to your provider and company security policy.

## Route optimization limits

**Route Optimization** supports up to **10 distinct delivery points** selected for optimization. Fixed start and end points keep their positions and are included when comparing route distance or duration.

Shipper TMS automatically divides larger distance calculations into requests that fit the Google Maps or Azure Maps limits. You do not need to reduce a ten-point delivery route just because its start or end adds more distance pairs.

If a request fails or a required distance cannot be resolved, optimization stops with an error and does not apply a new stop order. Check the provider message, coordinates, and any manually maintained [distance entries](distance-matrix.md), then retry.

## Troubleshooting

| Problem | Check |
|---|---|
| Geocoding does not return coordinates | Provider key, map provider selection, address quality |
| Route does not show | Coordinates, provider key, browser restrictions, route stop data |
| Distance does not update | Provider selection, key, route stop coordinates, [Distance Matrix](distance-matrix.md) |
| Truck-aware routing is ignored | Azure Maps provider, unit type, [Vehicle Routing Profile](vehicle-routing-profiles.md) |

## When to recalculate distance

Recalculate distance and duration after changing:

- shipper or consignee address;
- route stop order;
- carrier depot/start/end map location;
- map provider;
- vehicle or logistic unit type used for Azure truck routing;
- vehicle routing profile restrictions.

## Related

- [Google Maps integration](googlemapintegration.md)
- [Azure Maps integration](azuremapsintegration.md)
- [Vehicle Routing Profiles](vehicle-routing-profiles.md)
- [Distance Matrix](distance-matrix.md)
- [Map Locations](maplocation.md)
- [Transport Request](transportrequest.md)
- [Transport Order](transportorder.md)
