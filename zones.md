---
title: "Zones"
description: "Use Zones to group locations geographically and connect internal zone logic with telematics geofences in Shipper TMS."
---

# Zones

Use **Zones** when your company wants to plan and classify transportation by geographic area instead of only by address.

Typical zone examples:

- depot areas,
- delivery regions,
- warehouse yards,
- terminal zones,
- telematics geofences.

![Zone card with planning geometry](resources/zones/screenshot-zone-card-geometry.png)

## How to work in this page

Use the Zone card when the business needs planning areas or geofence-style grouping.

1. Fill **Code**, **Description**, and **Type Code** in **General**.
2. Keep **Active** turned on only for zones that should be used.
3. Choose the main geometry type in **Primary Geometry**.
4. For a circle, fill center latitude, center longitude, and radius.
5. For a polygon, maintain points in **Zone Points**.
6. Use **Additional Geometries** when the zone has multiple areas or holes.
7. Set default carrier, vehicle, or driver only when this zone usually uses those resources.
8. Use **Zone Carriers** when more than one carrier serves the zone.
9. Choose **Show on Map** to visually review the geometry.

## Two zone layers you should know about

| Layer | Purpose |
|---|---|
| **Zone** | Your internal Shipper TMS zone used for planning and master data |
| **Telematics Zone** | Provider snapshot imported from Geotab, Samsara, or Webfleet |

This separation lets you keep your own business structure while still connecting to external geofences.

## Use zones for planning and rating

Use standard zones when the business needs simple geographic classification.

Common uses include:

- assigning a default carrier, vehicle, or driver for an area,
- filtering or grouping transport demand,
- supporting route and delivery-region planning,
- using zone-carrier relationships for service coverage,
- reporting demand by region.

For this use, a zone can be useful even before detailed geometry is maintained.

## Use zone geometry for maps, routing, and geofence scenarios

Use zone geometry when the system or integration needs a physical area, not just a code.

| Geometry option | Use it when |
|---|---|
| Circle | A depot, yard, or stop can be represented by a center point and radius |
| Polygon | A delivery area, terminal, or city region needs a precise boundary |
| Additional geometries | One business zone has multiple areas or exclusion holes |

Telematics integrations can synchronize provider geofences into telematics zone records. Map or review those records before relying on them for dispatch or execution logic.

### Polygon points and boundaries

Enter polygon points in boundary order. You can repeat the first point at the end or enter the same point in consecutive rows; these repeats do not change the area used by **Assign Zone**. Stored points remain in the order entered or imported.

Each polygon area or hole needs at least three different points that do not all lie on one straight line. You can save points while entering an unfinished contour, but it does not match any location until it meets this requirement. Other areas and zones can still match locations.

A point on the boundary of a main area belongs to that area. A point inside a hole or on its boundary is excluded from the associated area. Holes apply only to areas with the same **Part No.**; another part of a multi-area zone can still include the location.

### Circle radius and generated Geotab zones

Enter a positive **Radius (m)** for a circle. Local zone matching calculates the spherical distance from the centre in metres, including for circular exclusion areas; the longitude scale is not treated as constant across latitudes.

When a stop needs a **newly generated Geotab zone**, its circle is exported as an inscribed 48-sided polygon. For ordinary small zones, the boundary between vertices is approximately 0.214% of the radius inside the ideal circle: about 21 cm for a 100-metre radius. A point extremely close to the circle boundary can therefore be inside the local circle but outside the generated polygon.

New circle generation reports an error for an invalid radius or coordinate range, or when the circle touches/crosses the 180-degree meridian or reaches a pole. It does not silently substitute a rectangle. Use an appropriate existing external-zone mapping or adjust the geometry for these export cases. Local circle matching does not have the single-polygon export restriction.

Existing mapped zones and previously generated stop-zone references are reused, not automatically rebuilt. Updating Shipper TMS does not repair contours already stored in Geotab or reassign existing Map Locations. Review those separately; do not delete external zones that active routes still reference.

## Create an internal zone

1. Search for **Zones**.
2. Choose **New**.
3. Fill in **Code**, **Description**, and **Type Code**.
4. Set **Active**.
5. Choose the geometry style:
   - circle,
   - polygon.
6. Enter the geometry data.
7. If needed, set default carrier, vehicle, or driver values for the zone.

## Advanced geometry

Use additional geometries when one zone needs:

- multiple separate areas,
- or a hole inside a larger area.

This is useful for complex yards, terminals, or city regions.

## Link a zone to a Map Location

1. Open the [Map Location](maplocation.md).
2. Make sure the location has coordinates.
3. Choose **Assign Zone** or fill the zone reference directly.

If several active zones contain the location, **Assign Zone** offers a choice of matching zones. Avoid commas in zone codes and descriptions used in this menu: commas are interpreted as option separators. Cancelling keeps the current assignment.

After that, the Map Location can be used with a geographic zone context during planning and integration.

Existing zone assignments stay in place after an update. If a location was previously assigned using a polygon with repeated points, review its zone reference and use **Assign Zone** to recalculate it where appropriate. If no zone matches, clear or correct the previous **Zone Code** manually.

## Zones and telematics

If you use [Telematics](telematics.md):

- provider zones can be synchronized into **Telematics Zones**,
- internal zones can be mapped to those external zones,
- published stops can use the mapped geofence reference.

## Sync policy

Use the zone **Sync Policy** to decide how external updates should behave:

- keep the zone fully manual,
- import once and maintain internally,
- mirror the external provider,
- or allow manual override.

## Related

- [Map Locations](maplocation.md)
- [Telematics](telematics.md)
- [Transport Order](transportorder.md)
