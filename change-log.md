---
title: "Change Log"
description: "Recent features, fixes, and upgrade notes by Shipper TMS version."
---

# Change Log

## 28.7.2.0

- Loading and unloading comment fields are visible to users who lack permission to create Transport Orders. This applies to customer, vendor, ship-to address, and order address cards, as well as sales and purchase orders and returns.

## 28.7.1.0

- Added a Shipper TMS entitlement for delegated Dynamics 365 partner administrators (GDAP).

### Warehouse document integration events

Codeunit 73110614 `TMAS Transport Warehouse Docs.` publishes these events when **Create Warehouse Documents** runs from a Transport Order. They apply in both grouping modes, **By Transport Request** and **By Transport Order and Location**.

| Event | When it runs | What a subscriber can do |
|---|---|---|
| `OnSkipTransportRequestForWarehouseShipment` | Once per Transport Request considered for warehouse shipment, before its outbound quantities are included. | Use `TransportRequestHeader` and `TransportLine` to decide whether to set `SkipTransportRequest` to `true`. In a grouped shipment, skipping one request excludes only its share of the quantities. |
| `OnBeforeInsertWarehouseShipmentHeader` | Once per new Warehouse Shipment header, after TMS prepares it and before insertion. | Use `TransportOrderNo` to read the originating order and fill fields on `WarehouseShipmentHeader`, which is passed by reference. For example, copy **External Tracking Number** to **External Document No.** |
| `OnBeforeInsertWarehouseReceiptHeader` | Once per new Warehouse Receipt header, after TMS prepares it and before insertion. | Use `TransportOrderNo` to read the originating order and fill fields on `WarehouseReceiptHeader`, which is passed by reference. For example, copy **External Tracking Number** to **Vendor Shipment No.** |

For the shipment skip event, `TransportLine` is the first location stop in route order. When grouping by order and location, the first available route stop is used if the request has no location stop.

## 28.7.0.0

- **Create Warehouse Documents** now supports Transfer Orders. Create shipments at the sending warehouse. Once goods are in transit, run the action again to create receipts at the receiving warehouse. Existing warehouse lines count against the available quantity.
- A transfer that uses the **Direct Transfer** posting method requires the full order on one warehouse shipment and **Require Receive** turned off at the destination.
- Updated German, Spanish, French, Dutch, Romanian, and Turkish interface translations.

## 28.6.16.0

- New Transport Requests use the saved geographic zone, route, and route sequence from their source document, including posted documents. Batch creation groups sources with matching planning values and compatible endpoints.
- **Transfer Planning Source** selects whether the sending or receiving warehouse supplies transfer defaults. The sending warehouse is the default. On upgrade, the former destination zone fills an empty common zone on existing transfer documents.

## 28.6.15.0

- Sales invoices created with **Get Shipment Lines** retain the shipment's existing transport plan. The invoice can be released and posted before the Transport Order, and separately entered eligible lines can still create transport demand.
- Fixed split planning for Transport Request numbers that contain filter characters such as `*` or `|`.
- Hid **Assign to TMS Agent** on the Sales Orders, Purchase Orders, Transport Requests, and Transport Orders lists.

## 28.6.12.0

- Set warehouse shipment and receipt grouping independently. Both default to **By Transport Request**. Choose **By Transport Order and Location** to combine requests for the same warehouse on a trip. **Transport Allocations** shows each request's share on open and posted warehouse lines.
- Open posted warehouse shipments and receipts, including partial postings, from the Transport Order.
- Added a filterable **Planned Date** to the planning worksheet's **Source Lines**.
- Fixed permission errors when opening warehouse allocations and the stale-page error when deleting a Sales Order linked to Transport Requests.

## 28.6.9.0

- Standard Business Central users can release and post sales, purchase, and transfer documents without a TMS license. Shipper TMS maintains transport links and creates requests where configured.
- **Shipper TMS License** shows license and permission checks separately. Source document cards identify linked transport documents and explain access issues. Added **Clear TMS Log** for administrators.
- Batch creation from sales and purchase lists previews which documents will be processed or skipped and reports the results after confirmation.
- The Dispatcher Role Center checks load peaks along the entire route. Fixed Scheduler refresh after order creation, time slot selection on Sales Return Orders, and capacity warning details.
- Samsara visits to the same waypoint keep distinct stop identifiers. Dispatch assigns the route to the selected driver or to the vehicle when no driver is selected. Failed inbound messages can be replayed with their original line breaks.
- Fixed an error when deleting an unposted Purchase Invoice opened from Transport Order Charges.

## 28.6.8.0

- Fleet Map opens with saved vehicle positions from the current company's telematics setups when launched from the Agent or Dispatcher Role Center.
- Deleting a Posted Transport Order now also removes its posted charge assignments and vehicle configuration.

## 28.6.7.0

- **Cargo Details** shows a Transport Order's cargo by drop, customer, item, or logistic unit. It opens by drop and shows packed and unpacked quantities.
- **Shipper TMS - Report Selection** provides seven report categories with their own layouts and print order. **Delivery Note By Drop** is the standard Delivery Note. The pay-to vendor's document layout can override the default for emailed loading manifests. Review custom Delivery Note selections after upgrading.
- Driver planning detects overlapping bookings, including handling time and bookings that run beyond their slots.
- Route optimization splits Google and Azure distance matrix requests into smaller batches to handle routes with up to ten distinct delivery points.
- New warehouse receipts use the correct remaining quantity on partially received Purchase Orders and Sales Return Orders.

## 28.6.6.0

- Freight allocations use the source currency and the remaining allocation basis. Sales charges retain their net amount when added to a document with VAT-inclusive prices. Carrier pricing applies the flat fee once per matching rate and respects the selected vehicle profile and final unload-stop setting.
- Use **Source Documents** on a Transport Request to open the original document or a posted document, including records from partial postings.
- Fixed geographic zone matching for overlapping areas and polygon holes. Map Location accepts a valid zero latitude or longitude.

## 28.6.4.0

- Releasing a changed Transfer Order reconciles existing requests with its current quantities and warehouse addresses. Full and partial transfer posting preserve active transport allocations, including through supported shipment undo.
- Corrected gross and net weight calculations when changing the unit of measure on a Transport Request. Logistic unit estimates now include net weight.
- A Map Location remains valid when source address text changes if the point is still linked to the correct source.
