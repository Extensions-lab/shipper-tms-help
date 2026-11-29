---
title: "Map Locations"
description: "Create and maintain Map Locations for geocoding, route display, distance calculations, zones, and planning in Shipper TMS."
---

# Map Locations

Use **Map Locations** to store the real geographic point used by transportation planning.

A Map Location can represent:

- a customer delivery point,
- a vendor pickup point,
- the company address,
- a warehouse,
- a depot,
- a port, hub, or airport,
- or any other stop used in transport.

![Map Location geocoding](resources/maplocation/screenshot-map-location-geocoding.png)

## How to work in this page

Use the Map Location card to keep address, coordinates, and zone data correct.

1. Fill **Description** and **Type Code** so planners understand what the point represents.
2. If the location is linked to a customer, vendor, ship-to address, order address, location, company, or contact, fill the **Link to system** fields.
3. Review the copied address and contact information.
4. Choose **Geocode address** when the location has an address but no coordinates.
5. Choose **Show on map** to review the map point.
6. Choose **Assign Zone** when zones are configured and the point should be linked to a zone.
7. Choose **Distance Matrix** when a manual distance or duration is needed for this point.
8. If the map point is not exact, open the map and use the exact-place actions to move the marker.

## Create a Map Location manually

1. Search for **Map Locations**.
2. Choose **New**.
3. Fill in:
   - **Description**
   - **Type Code**
   - address fields
4. Choose **Geocode address**.
5. Review the coordinates.
6. If needed, choose **Assign Zone**.

## Create a Map Location from an entity

You can also create a Map Location from:

- **Customer**
- **Ship-to Address**
- **Vendor**
- **Order Address**
- **Location**
- **Company**
- **Contact**

When you create the location from the source record, Shipper TMS fills the source link and copies the address values automatically.

Transport Request map validation checks that a selected map exists and belongs to the expected source. The map's address fields are independent of the source document and master data: changing punctuation or other address text does not block release, posting or request updates. Correctly linked purchase destination defaults remain available after such changes. Select a different map when the intended physical pickup or delivery point changes; address edits do not automatically replace the selected map or update its coordinates.

## Map locations for sales returns

When selecting **Map Location** on a sales return or credit memo, use a Customer map for the pickup address entered in that document's **Sell-to** fields. The hidden standard Ship-to Code does not select the return pickup point.

Creating a map location from that field copies the address from the exact return document. The same applies to new map locations opened from a posted sales credit memo or return receipt, using the posted document's saved address. An ordinary Sales Order with the same document number is not used as the address source.

After changing a return's physical pickup place, review the selected map location and select or create another point if needed. Textual address differences alone do not prevent synchronization. Existing map locations and the Customer card are not automatically rewritten.

## Purchase supplier and destination maps

On a purchase document, **Map Location** is the supplier point: Buy-from for a normal purchase and Ship-to for a return to the vendor. **Destination Map Location** on normal purchases is a separate delivery point. It follows the selected customer or header location, or describes the company/custom delivery address.

Creating a map from either field uses the corresponding address saved on the exact source document, including its document type. It does not substitute an order or return with the same number or overwrite an existing map.

In company-address mode, lines with their own **Location Code** use that location's map. Lines with a blank **Location Code** use the company destination. If Shipper TMS reports that a selected point belongs to a different source, check **Link to system** on the Map Location card. For example, a map selected for a warehouse must link to that warehouse even if another location has the same street address.

## Company Map Location

Create a **Company** Map Location when source document lines may not have a Business Central **Location Code**.

Use this setup when your company does not maintain warehouses on sales or purchase lines, but you still need a real geographic point for route display, distance, and duration.

1. Open **Map Locations**.
2. Create a Map Location for the company address.
3. Set **Source Type** to **Company**.
4. Geocode the address or set the coordinates manually.
5. Open **Company Information**.
6. Fill **Default Map Location** with that Company Map Location.

After this setup, Transport Requests created from lines without **Location Code** use the company Map Location as the company-side endpoint. This is a transportation planning point only. It does not create a Business Central location and does not make warehouse documents available for those blank-location lines.

## Search for the address on the map

Once the location has known coordinates, choose **Show on map** and wait for the map to load. Choose **Find Address On Map** to fill the search box with the address from the Map Location card. Review or edit the text, then choose **Search**.

Each time you choose **Find Address On Map**, the card address replaces the text in the search box, including after leaving or cancelling **Set the Exact Place**. Editing the search text does not change the address stored on the card.

## Fine-tune the coordinates

If the geocoded point is close but not exact:

1. Open the map viewer for the location.
2. Choose **Set the Exact Place**.
3. Move the marker to the correct point.
4. Choose **Save Exact Place**.
5. If needed, use **Cancel Exact Place** instead of saving.

## Enter or clear coordinates

You can enter **Latitude** and **Longitude** directly on the card. Latitude must be between -90 and 90, and longitude between -180 and 180. A zero latitude is a point on the equator; a zero longitude is a point on the prime meridian. Points such as `(0, 30)` and `(51, 0)` can be displayed on the map, assigned a zone, and used for route calculations.

When both coordinates are zero, **Position Is Set** distinguishes a confirmed point at `(0, 0)` from an empty location. Select it only when `(0, 0)` is the intended geographic point. Geocoding and **Save Exact Place** confirm the selected coordinates automatically. Existing valid coordinate pairs with at least one nonzero value remain usable even when **Position Is Set** is cleared.

To remove a position, choose **Clear Coordinates**. This clears both coordinates and **Position Is Set**, and removes the point marker. Manually setting both coordinates to zero also clears the confirmation. Clearing the flag alone does not remove a coordinate pair that has a nonzero value. Clearing **IATA Airport Code** also clears its coordinates and confirmation.

## Different business stops at the same coordinates

Different customers or delivery points can use separate Map Location codes even when they are in the same building and have exactly the same GPS coordinates. Shipper TMS keeps these records as separate business stops, including their separate load or unload actions, but treats the travel leg between them as **0 distance / 0 duration**.

Only an exact match of valid latitude and longitude values is treated this way. Nearby points are still sent to the selected map provider because they can represent different entrances, road levels, or opposite sides of a divided road.

## Use zones with a Map Location

If your company uses [Zones](zones.md):

1. Make sure the Map Location has coordinates.
2. Choose **Assign Zone**.
3. If one active zone contains the point, Shipper TMS assigns it automatically. If several match, choose the zone to save. If none match, check the point, the zone boundaries and the zone's **Valid From** and **Valid To** dates.

This is useful when the stop should carry a zone or geofence reference instead of only raw coordinates.

## When to use Distance Matrix

Use **Distance Matrix** when you need to store a manual distance or duration between two points, for example:

- port-to-port moves,
- locations where a provider route is not usable,
- company-specific planning exceptions.

## Related

- [Map Location Types](maplocationtype.md)
- [Zones](zones.md)
- [Map Providers](mapproviders.md)
- [Transport Request](transportrequest.md)
- [Transport Order](transportorder.md)
