---
title: "Transport Request"
description: "Use Transport Requests to capture what must be moved, from where, to where, and when in Shipper TMS."
---

# Transport Request

A **Transport Request** is the planning document in Shipper TMS.

It answers four questions:

- what must be moved,
- from where,
- to where,
- and when.

Use a Transport Request before you build the trip in a [Transport Order](transportorder.md).

The diagram below shows how a Transport Request works as the architecture layer between source documents and transport execution. It can also separate source demand by transportation condition before planning, helping planners keep incompatible cargo in separate requests, loads, or compartments.

![Transport Request architecture layer showing source documents, transport conditions, and transport planning](resources/transportrequest/transport-request-architecture-layer.png)

![Transport Request example showing load point, unload point, and route actions](resources/transportrequest/tr5.png)

## Before you start

Make sure that:

- [TMS Setup](setup.md) has **Transport Request Nos.** filled.
- The source document has eligible item quantities that are not already fully assigned to transport.
- Unposted sales, purchase, and transfer documents are **Released** before you create requests from them.
- The request has **Load Date And Time** and **Unload Date And Time** before you release it.
- Map locations or complete addresses exist if you want route display, distance, or duration.

## What a Transport Request contains

A Transport Request can contain:

- source document lines,
- shipper and consignee information,
- load and unload dates,
- route and route sequence,
- transportation condition,
- calculated totals such as weight, volume, footage, and estimated logistic units.

## Change the request number

You can change **No.** on an **Open** request that is not assigned to a Transport Order,
provided the configured request number series allows **Manual Nos.** and the new number is free.
The saved estimated logistic units and their contents stay with the request under its new number;
changing the number preserves the estimate without recalculating it.

If the new number already has leftover estimated units or estimate lines, the rename is rejected.
Choose another number or ask your administrator to review those records. Estimates left under old
numbers by earlier versions are not automatically recovered.

## Loading and unloading comments

Customers, vendors, Ship-to Addresses, and Order Addresses support up to **250 characters** in each shipment, receipt, or return loading and unloading comment. A new Ship-to Address copies all four comments from its customer; a new Order Address copies all four from its vendor, preserving the full text.

## Weights and units of measure

When a request is created from a source document, its line keeps the source gross weight, net weight, and volume per source unit. Posted source quantities and conversion factors are not replaced by today's item-unit defaults. Manual and automatic logistic-unit estimates receive gross and net weight separately.

Enter **Qty. to Transport** in the item unit used on the source document line. For example, if the line is in pieces, enter 12 pieces for a carton containing 12. Both the item unit and its saved conversion factor must match the source when the request line is saved. To use a different item unit on an unposted source, change the source line and release the document again, then verify the resulting allocation. See [Transport Request line units and weights in the API](api.md#transport-request-line-units-and-weights).

### Physical logistic unit capacity

In **Logistic Units**, choose a highlighted weight or volume to see the exceeded filling limits for that physical unit. One message lists only the exceeded measures; each line shows the actual contents value and the configured limit in the same base unit of measure. If both weight and volume exceed their limits, both appear in that message. Volume is hidden by default.

Warnings depend on the corresponding filling control being enabled for the logistic unit type. Values equal to or below the limit do not warn. A zero limit still warns for positive contents when its control is enabled.

## How requests are created

| Method | Use it when |
|---|---|
| **Automatic creation from released documents** | TMS Setup is configured to create requests during document release |
| **Create Transport Request** on a source document | The remaining eligible quantities should become requests immediately |
| **Transport Request Planning** | You need partial quantities or several requests from one document |
| **Get Source Documents** on a request | You want to add more released source lines to an Open request |
| **Document lists** | You want to create requests for several documents in bulk |

For supported document types, see [Source Documents](source-documents.md).

On a source document card, **Transport Requests** opens linked **Open**, **Released**, or **Assigned** requests. **Transport Orders** opens linked unposted orders. To find a completed trip, select **Transportation Documents**. If the source also has an active order, that order takes priority. To find the completed trip by number, open [Posted Transport Orders](posted-transport-orders.md).

## Add more source lines to an Open request

Use **Get Source Documents** again when an **Open** request needs more cargo. You can select another compatible released document or an available remainder from a source already included in the request. Only quantities still available for transport are added; selecting the same source again does not duplicate quantities already allocated.

For an empty request, the first selected source initializes the header. For a request that already has lines, the existing cargo, shipper and consignee, planned dates, route, and transportation condition are preserved. Selected sources must fit both physical addresses and the condition, route, and schedule restrictions already set on the request.

The request and sources are checked again when you confirm the selection. An incompatible or no longer eligible source causes an error without partially adding the selection. A source with no available quantity adds no cargo. Automatic creation and synchronization during source document release continue to follow the [source document settings](source-documents.md).

If automatic logistic unit estimation is disabled, your existing manual estimates are kept. After adding cargo, review them when prompted or use **Estimate** to rebuild them.

## Plan another trip from the same source

Current **Open**, **Released**, and **Assigned** requests reserve their quantities for planning. Once a request is deleted or posted with its Transport Order, that quantity can be planned again. Posted requests remain in the history of the previous trip.

Posting a Transport Order records the trip and its costs. It does not confirm that every planned item was delivered. If goods were left behind, not delivered, or returned, open **Transport Request Planning**, select the items, and enter the quantity needed for the next trip. The same goods can be planned again after each posted trip, as often as needed; only quantities in current active requests limit the next plan.

**New Transport Request** applies the selected quantities only to the requests created by that action. Existing requests keep their cargo and allocated quantities, including when a new request number contains characters such as `*` or `|` that Business Central also uses in filters.

The source document's transportation status reflects its current active plan. When no active plan remains, **Delivered** indicates that posted transport history exists. This is an indication of recorded trips, not confirmation that the planned goods arrived, and it does not prevent another request.

On Transport Request lines, the read-only **Repeat Delivery** flag indicates that a posted Transport Request already exists for the same source document line. It checks the source type, subtype, document number, and line number. History from another shipment or invoice does not set the flag. The flag is calculated from the current history and does not change the quantity available for planning.

When the Transport Order is posted, this flag is saved on its posted request lines. All requests in the same trip use the history that existed before any of those request lines were posted, so they do not mark each other as repeat deliveries. The saved flag does not change when later trips are posted. Earlier history created before this field was introduced is not recalculated.

An unposted source document must still have outstanding quantity in Business Central. For goods already shipped or received in Business Central, use a supported posted source document. Active requests from a posted sales shipment and its invoice share the quantity of the related shipment; purchase receipts and invoices follow the same rule. This applies in either order of request creation, including partial and combined invoices, while each source line also keeps its own quantity limit. Existing requests keep their source links. A standalone invoice without a related shipment or receipt keeps its own limit. Posting the requests with a Transport Order releases the quantity for another trip. Transport planning does not check stock availability. See [available quantities and repeat planning](source-documents.md#available-quantities-and-repeat-planning).

On an unposted Sales Invoice, item lines added with **Get Shipment Lines** are for invoicing only. Release and post the invoice as usual. The original shipment request keeps its quantity and Transport Order assignment. Standalone item lines on the same invoice remain eligible for planning. See [Invoice a posted sales shipment before posting transport](source-documents.md#invoice-a-posted-sales-shipment-before-posting-transport).

With automatic request creation on release enabled, releasing the source document again can plan all currently free outstanding quantities, including quantities from previously posted TMS trips. Use manual planning to select only the items needed for another trip.

## Zone and route on requests

When a new Transport Request is created from a source document, **Geographic Zone Code**, **Route No.**, and **Route sequence** come from that source document's header. Manual values, empty zone or route, and a sequence of zero are preserved. Request creation does not replace them with current customer, vendor, or warehouse defaults.

| Source documents | Planning values used by the request |
|---|---|
| Sales Order, Sales Invoice, Sales Return Order, Sales Credit Memo; Posted Sales Shipment, Posted Sales Invoice, Posted Sales Return Receipt, Posted Sales Credit Memo | Zone, route, and sequence on the selected sales document |
| Purchase Order, Purchase Invoice, Purchase Return Order, Purchase Credit Memo; Posted Purchase Receipt, Posted Purchase Invoice, Posted Purchase Return Shipment, Posted Purchase Credit Memo | Zone, route, and sequence on the selected purchase document |
| Transfer Order, Posted Transfer Shipment, Posted Transfer Receipt | Common **Geographic Zone Code**, route, and sequence on the selected transfer document |

For a posted source, the request uses the values saved on that posted document. It does not read the original order or current master-data defaults again. Address selection remains separate from these planning fields: requests may have different warehouse addresses while sharing the source header's zone and route.

During batch creation, sources with different zones, routes, or sequences produce separate requests. Empty values and zero sequence participate in this comparison. Sources with matching values can still share a request when the other grouping rules match. When using **Get Source Documents** on a new empty request, select sources with the same three planning values; a mixed selection is rejected before cargo lines are added. Adding sources to a request that already contains cargo follows its existing selection rules.

New requests created through Split Planning also use the current source header's planning fields, even when an existing request supplies their address details.

Existing Transport Requests are not bulk recalculated. Review header values before creating a new request from an older document; an empty header value remains empty on the new request. The one-time initialization of the new common zone on older transfer documents is described below.

### Transfer zone and route

On the Transfer Order, open **Transportation** and review **Geographic Zone Code**, **Route No.**, and **Route sequence** in the **Route** group. In TMS Setup, **Transfer Planning Source** determines which warehouse supplies these three defaults. The initial setting is **Transfer-from Location**. Choose **Transfer-to Location** to take defaults from the receiving warehouse. Selecting a different warehouse on the configured side copies its zone, default route, and sequence to the order. See [Transfer planning defaults](setup.md#transfer-planning-defaults).

You can edit the three planning fields on an **Open** Transfer Order while Business Central allows changes to its transfer details. Revalidating the same warehouse code or changing the warehouse on the other side preserves your entries. A new request uses the values saved on the transfer, including blank values. Changing the setup applies to future warehouse selections.

Posted Transfer Shipments and Posted Transfer Receipts show the three planning fields saved at posting. A new request from either document uses those saved values. The update that introduces the common zone fills an empty **Geographic Zone Code** on an existing Transfer Order, Posted Transfer Shipment, or Posted Transfer Receipt when it has a saved **To Geographic Zone Code**. It copies that destination zone once.

## How load and unload points are selected

Every Transport Request needs a load point and an unload point. When a request is created from a source document, Shipper TMS derives those endpoints from the document line and header.

| Source scenario | Load point | Unload point |
|---|---|---|
| Sales shipment or sales invoice line with **Location Code** | Location | Customer or ship-to address |
| Sales shipment or sales invoice line without **Location Code** | Company Information | Customer or ship-to address |
| Sales return or sales credit memo line with **Location Code** | Sell-to address saved on the return document | Location |
| Sales return or sales credit memo line without **Location Code** | Sell-to address saved on the return document | Company Information |
| Purchase order, receipt or invoice | Document Buy-from address | Customer, header location, line location or custom address under the purchase rules below |
| Purchase return or purchase credit memo line with **Location Code** | Location of the line | Document Ship-to address of the vendor |
| Purchase return or purchase credit memo line without **Location Code** | Company Information | Document Ship-to address of the vendor |
| Transfer Order, Posted Transfer Shipment or Posted Transfer Receipt | Transfer-from warehouse with the address saved on the source document | Transfer-to warehouse with the address saved on the source document |

When a scenario uses the location of the source line and that **Location Code** is blank, Shipper TMS uses the company endpoint. An explicit destination on a purchase header follows the rules below instead.

### Purchase delivery rules

The pickup address always comes from the purchase document's **Buy-from** fields, including values copied from an alternate vendor address. The destination follows this priority:

| Purchase header | Delivery destination |
|---|---|
| Customer is selected | The customer and the document's Ship-to address, even if the header also contains a Location Code |
| No customer; Location Code is filled | That header location, using the document's Ship-to address |
| No customer or header location; company address mode | The Location Code of each line; lines without a location use the document's company Ship-to address |
| No customer or header location; Custom Address | The document's Ship-to address for all lines, regardless of their accounting locations |

Only company-address mode divides a normal purchase by line locations. In the other modes, line locations are retained for Business Central accounting; transportation conditions can still create separate requests.

**Map Location** identifies the supplier point. **Destination Map Location** identifies an explicit delivery point or the company destination for blank-location lines. In company mode, lines with a location use that location's map. Select a point representing the intended pickup or delivery place. The map must exist and belong to the corresponding source; its address text does not have to match the document or location card. Differences in punctuation, street, city, postcode or other address fields do not block release, posting or request creation, and do not discard a correctly linked default map.

The company/custom mode is saved with the document, so changing Company Information alone does not reinterpret an existing saved mode. For older documents without a saved mode, the first determination uses the current company address. Name or phone changes alone do not change an established transportation destination mode.

Purchase returns follow their own direction: **line location → Ship-to address of the vendor on the return document**.

To use this scenario, fill **Default Map Location** on **Company Information** with a Map Location whose source type is **Company**. This Map Location is used for route display, distance, and duration. It does not create or require a Business Central warehouse location and does not change inventory or warehouse posting behavior.

### Purchase zone and route

On a Purchase Order or Purchase Invoice, **Geographic Zone Code**, **Route No.**, and **Route sequence** start with the vendor defaults. Selecting an **Order Address Code** replaces them with that alternate vendor address's defaults. Selecting a delivery destination updates the document fields as follows:

| Ship-to selection | Zone, route, and sequence on the purchase document |
|---|---|
| Location | Defaults from the selected header location |
| Customer Address | Defaults from the selected customer; a selected Ship-to Address supplies its zone and sequence, and its route when filled. An empty Ship-to route uses the customer's default route. |
| Default (Company Address) or Custom Address | Cleared; enter the required values on the purchase document |

A new Transport Request copies these three fields from the source purchase document, including manual changes and empty values. Location defaults are not read again for these fields during request creation. If line locations create several requests, all of them keep the zone, route, and sequence from the purchase header while retaining their own delivery addresses. Requests created from posted purchase receipts or invoices use the values saved on that posted document.

Purchase returns retain their existing vendor and order-address defaults. Installing this change does not recalculate existing purchase documents or Transport Requests. Review the document values before creating new requests from an older document.

## Drop shipment

For **Drop Shipment** Sales Order lines, Shipper TMS creates the Transport Request from the Sales Order, not from the Purchase Order.

The route is:

```text
Vendor or order address -> Customer or ship-to address
```

The Sales Line **Location Code** is not used for this route. Shipper TMS uses the linked Purchase Order line to identify the vendor pickup point. If the drop shipment Sales Line is not linked to a Purchase Order line, request creation stops and asks you to create or link the Purchase Order first.

Purchase Order lines marked **Drop Shipment** are skipped during Transport Request creation. This prevents duplicate requests for the same vendor-to-customer movement.

## Statuses

| Status | Meaning |
|---|---|
| **Open** | The request can still be prepared and adjusted |
| **Released** | The request is ready for planning |
| **Assigned** | The request is assigned to a Transport Order |

Allowed status movement is:

```text
Open -> Released -> Assigned
Released -> Open
```

## Important rules

- Only **Released** requests can be assigned to a Transport Order.
- A request in **Assigned** status is already assigned to a Transport Order and is no longer freely editable or available in the planning pool.
- If the request is removed from the Transport Order, it can return to **Released**.
- For unposted source documents, manual creation from the document card requires the source document to be **Released**.
- A request line must use the item unit of measure and quantity-per-unit factor stored on its source document line. This rule also applies to API changes. To use another item unit, change the source document and reconcile/recreate the request through the normal workflow.
- Older requests with a different item unit or factor are not converted automatically. Recreate the affected line from its source and verify the selected quantity before saving, releasing, assigning or creating warehouse documents. Posted transport history is unchanged.

## Undo after transport planning

Business Central **Undo** is supported for posted sales shipments, purchase receipts, sales return receipts, and purchase return shipments. Affected active requests are linked back to the original unposted order or return order. Their planned quantities, units of measure, and recorded cargo values are preserved. Linked logistic units return with the source and remain available on the requests.

After a partial shipment or receipt is undone, request lines for the restored quantity and the earlier outstanding quantity can remain separate. Both refer to the restored order line, and their total allocation must fit its available quantity.

- An assigned request stays on its Transport Order while that order is **Open** or **Released**. An **In Progress** order prevents Undo; resolve the execution state through the normal Transport Order workflow first.
- If the restored order has insufficient available quantity, its item, variant, location, item unit or unit factor no longer matches the planned cargo, or logistic units cannot be assigned unambiguously, the entire Undo operation is rejected. Resolve the reported conflict before retrying.
- Corrected originals and their reversing posted lines are excluded from new transport planning. Use the restored order for any remaining demand.

Posted Transport Requests and Transport Orders remain unchanged. This behavior applies when Undo is performed; it does not automatically repair requests left behind by Undo operations completed before this support was introduced.

## Change a source address after planning

When you release an unposted Sales or Purchase document again, or run **Create Transport Request**, Shipper TMS reconciles the source address and quantities with its existing active requests. Existing requests are synchronized on release even when automatic request creation is disabled; that setting controls creation of new requests. An unchanged source quantity preserves an intentionally partial allocation.

- Requests containing only that source document receive the updated customer or vendor address. Separate transportation conditions and planned quantities stay intact. For returns, the corresponding load or unload point is updated in the reverse direction.
- If an affected request also contains another source document or manual lines, the operation stops and identifies the shared request. Replan that request manually; it is not split automatically.
- Assigned requests can be updated while their Transport Orders are **Open** or **Released**. An **In Progress** order blocks the change. Posted transportation history keeps its original address.
- A selected **Map Location** must exist and belong to the correct source. Address text differences do not block synchronization. If the physical pickup or delivery place changes, review the selected map yourself; TMS does not infer that change from address text or rewrite the map's coordinates.

The corresponding Transport Order stops are updated. Previous distance, duration and dependent estimated arrival calculations are cleared; run the normal distance/time calculation again. Planned dates, route sequence and transportation conditions are preserved. Changing only a map, route or time does not trigger this source-address synchronization.

This applies to the customer point of Sales documents, the vendor point of ordinary Purchase documents, and both warehouse points of Transfer Orders. Transfer address text comes from the document's saved **Transfer-from** and **Transfer-to** fields. A change to the Location card alone does not replace those document addresses. The linked vendor pickup side of a drop shipment retains its separate source-line lifecycle.

For transfers, a text-only address edit keeps the selected map when the warehouse is unchanged. A warehouse change must use a map belonging to the new warehouse and remains subject to Business Central's restrictions after shipment. If one request contains both an unshipped Transfer Order remainder and a posted shipment portion, changing its common address is blocked for manual replanning; the shipped portion's route must not be changed with the remaining goods.

The purchase destination is also reconciled under the rules above. A change of a line location updates the transport point only when that location controls the route. Compatible location-only changes preserve request quantities, split allocations and Transport Order assignments. If a request would need several different pickup or delivery points, the operation stops for manual replanning instead of silently splitting the request. With an explicit purchase destination, changing a line location updates only its accounting snapshot.

Warehouse receipts generated from normal purchases use the actual source-line locations, separately from the transport delivery address. One request can therefore produce receipt documents for different accounting locations. Quantities are limited to the request allocation in the source-line unit of measure; a different request unit or factor is rejected before creating the affected warehouse document.

### Change the pickup address of a sales return

On a **Sales Return Order** or **Sales Credit Memo**, enter the pickup address in the document's **Sell-to** address fields. The change applies to that document; Shipper TMS reads its saved address instead of the current address on the Customer card. The return's **Ship-to** fields describe receipt of the returned goods and are not used as the customer pickup point. The receiving warehouse is determined by **Location Code** on each line.

Select a **Map Location** linked to the customer and representing the pickup place. Its address text may differ from the document. When you create a new map location from this field, its address comes from this return or credit memo. Reopen the document, change the pickup address and quantity, and release it again to synchronize eligible requests and their Transport Order stops.

For example, a fully allocated return of 100 units from address A to warehouse W becomes a return of 80 units from address B to W after those changes and re-release. Different transportation conditions and existing split allocations are retained subject to the new source quantity.

If a return request was created before source pickup tracking was introduced, changing its pickup address requires recreating the request from the source document. A pickup address changed directly on a tracked TR also requires manual review. A quantity-only change does not require recreation when the existing pickup already matches the source. Shared requests and In Progress orders retain the restrictions above.

New requests created from a **Posted Sales Credit Memo** or **Posted Sales Return Receipt** use the Sell-to address saved on that posted source. Existing posted transportation history is preserved.

## Review or override the route

For customer deliveries, the route is normally proposed from the Customer through the source document. The customer's **Available Routes** filter limits both the lookup and direct entry. See [Limit the routes available to a customer or vendor](route.md#limit-the-routes-available-to-a-customer-or-vendor).

When both endpoints are customers, the consignee customer's route filter takes priority. Otherwise, Shipper TMS uses the shipper customer's filter. No customer-specific filter is applied when neither endpoint is a customer.

You can change **Route No.** while the Transport Request is **Open** and not assigned to a Transport Order. Existing request lines do not prevent the change. For a **Released** request, choose **Reopen** first. For an **Assigned** request, remove it from the Transport Order before changing the route.

## Create Transport Orders by route

Use **Create Transport Orders by Route** on the **Transport Requests** list when a selection contains requests for several routes. In one confirmed operation, Shipper TMS creates exactly one Transport Order for each distinct **Route No.** and copies that route to the order. Each created order receives only the selected requests from its route group.

The command evaluates the selected rows as follows:

| Selected request | Result |
|---|---|
| **Released**, unassigned, and **Route No.** filled | Included in its route group |
| **Released**, unassigned, and **Route No.** blank | Listed as skipped and left available for planning |
| **Open** | Skipped and left Open |
| **Assigned** or already linked to an order | Skipped and listed |
| Any other unsupported status | Skipped and listed |

The confirmation shows how many orders and requests will be processed, with a count for each route and a separate list of skipped requests. If all selected requests are skipped, the action reports them and creates no orders.

The grouping key is **Route No.** only. **Geographic Zone Code** never splits a route group:

- when every request in a route group has the same nonblank zone, that zone is copied to the Transport Order;
- when zones differ, or when all zones are blank, the order's zone remains blank.

An error in any route group rolls back the operation, so the command does not leave only some of the requested Transport Orders behind.

## Reschedule requests

Use **Reschedule Date/Time** when one or more Transport Requests must be moved to another loading or unloading date/time after planning has started.

The action is available from:

- the **Transport Request** card,
- the **Transport Requests** list,
- **Customer Stop Pre-Planner** for selected customer-stop rows.

The wizard can update **Load Date And Time**, **Unload Date And Time**, or both. It works with **Open** and **Released** requests. Requests in **Assigned** status are shown in the review step and skipped.

For **New Load Time** and **New Unload Time**, use lookup to choose a value from the time-slot profiles used by the selected Transport Requests. If several requests are selected, the lookup combines the unique load or unload profiles from the selection. The time field is still editable, so the dispatcher can type any time manually when the change is intentional.

Before applying the change, the wizard shows:

- the current and new load/unload date/time values,
- requests that will be skipped,
- warnings when the new load or unload time is outside the related time-slot profile.

Time-slot warnings do not block the change. If the dispatcher decides that the new date/time is intentional, choose **Apply**. The wizard still preserves standard date validation, so **Unload Date And Time** cannot be earlier than **Load Date And Time**.

If either date/time on an eligible request has changed since you opened the wizard, **Apply** stops with an error identifying the request. None of the changes in that Apply operation are saved. Close and reopen the wizard to reload the current dates, enter the intended changes, and review the preview again. Choosing **Back** or pressing **Apply** again does not reload the dates.

The wizard also checks that standard date validation produces the values shown in the preview. If it would fill or adjust an unselected date/time, go back, select both load and unload date/time, and review the complete pair before applying.

## Edit planning dates

While a request is **Open** and unassigned, you can clear either **Load Date And Time** or **Unload Date And Time**. The cleared field stays empty, and the other date/time stays unchanged. You can save the Open request, but both date/time fields must be filled before you release it.

Entering a non-empty date/time still fills a missing opposite date/time using the existing start-of-day or end-of-day defaults. If the dates would put unloading before loading, the opposite date/time is adjusted using the same rules.

When you create a request or add source documents, a missing date in the source does not clear an existing or automatically proposed date/time. Applying a non-empty source date still follows the normal date-order rules.

## Before you release a request

Use this checklist before choosing **Release**:

| Check | Why it matters |
|---|---|
| **Load Date And Time** is filled | Required before the request can become available for planning |
| **Unload Date And Time** is filled | Required before the request can become available for planning |
| Source lines and quantities are correct | Released requests are what planners see in load-building pages |
| Shipper and consignee addresses are correct | Route, distance, warehouse, and map behavior depend on these values |
| Transportation condition is correct when used | Conditions can affect splitting, compatibility, and compartment planning |

![Transport Request created from source document](resources/transportrequest/screenshot-transport-request-after-source-document.png)

## How to work in this window

1. Review the **General** section and confirm the request status.
2. Review **Shipper** and **Consignee**.
3. Fill or adjust load and unload date/time values while the request is still **Open**.
4. Review **Lines**.
5. If you need to add more source lines, choose **Get Source Documents** while the request is **Open**.
   The [compatible selected source lines](#add-more-source-lines-to-an-open-request) are added without replacing the existing cargo or header.
6. If map locations are filled, choose **Show Route**.
   The route opens on the configured map provider.
7. Choose **Transport Time & Distance** to calculate distance and duration.
   The request stores the distance and transport duration returned by the map provider.
8. Choose **Estimate** when logistic unit estimation should be rebuilt.
9. Choose **Release** when the request is ready for planning.
   The status changes to **Released** and the request becomes available for Transport Order planning.
10. Choose **Assign to Transport Order** when you want to place this request into an existing Transport Order.
    The request status changes to **Assigned** after it is added to the selected order.
11. If the request is already assigned, choose **Show Transport** to open the related order.

## What changes after assignment

After a request is assigned to a Transport Order:

- the request leaves the general planning pool;
- the request status is shown as **Assigned**;
- the **Assigned To** field points to the linked Transport Order;
- most request changes must be made by changing the Transport Order plan or by removing the request from the order first.

Use the list page when you want to release, reopen, or assign multiple requests at the same time.

## Useful actions

| Action | Available when | Result |
|---|---|---|
| **Get Source Documents** | Request is **Open** | Adds eligible released source document lines |
| **Show Route** | Endpoints have map data | Displays the route on the map |
| **Transport Time & Distance** | Endpoints and map provider are valid | Calculates distance and duration |
| **Release** | Request is **Open** | Makes the request available for planning |
| **Reopen** | Request is **Released** and not assigned to a Transport Order | Returns the request to editing |
| **Reschedule Date/Time** | Request is **Open** or **Released** | Updates load and/or unload date/time after a warning review |
| **Assign to Transport Order** | Request is **Released** | Assigns the request to a new or existing Transport Order |
| **Create Transport Orders by Route** | At least one selected request is **Released**, unassigned, and has a **Route No.** | Creates one order for each route in the eligible selection |
| **Show Transport** | Request is **Assigned** | Opens the linked Transport Order |
| **Estimate** | Request has lines | Rebuilds estimated logistic units |

<a id="create-transport-orders-by-consignee-with-the-agent"></a>

## Create a Transport Order for one consignee

If you previously used **Assign to TMS Agent** for this task, you can now select the requests for each consignee directly on the list.

1. On **Transport Requests**, filter **Status** to **Released**.
2. Narrow the list by **Consignee Type** and **Consignee No.** to identify one recipient. Select the requests for the trip and check their unloading addresses if the consignee has several delivery sites.
3. Choose **Create New Transport Order** and confirm the selection. The selected eligible requests are assigned to one order.
4. Open the order when prompted and check the route stops. Repeat for each additional consignee.

## Typical workflow

1. Create the request from a source document.
2. Review addresses, route, dates, and totals.
3. Release the request.
4. Assign it to a Transport Order directly or through a planning tool.

## Troubleshooting

| Problem | What to check |
|---|---|
| **Release** fails | Fill **Load Date And Time** and **Unload Date And Time**. |
| **Get Source Documents** is unavailable | The request must be **Open**. |
| The request does not appear in planning pages | Only **Released** requests are available for planning. A request in **Assigned** status is already assigned. |
| **Assign to Transport Order** is unavailable | The request must be **Released**. |
| **Create Transport Orders by Route** creates nothing | Select at least one unassigned **Released** request with **Route No.** filled. |
| A request was skipped because its route is blank | To include it in a later run, reopen the request, fill **Route No.**, release it, and select it again. |
| You cannot change Route No. | Reopen a Released request. If it is Assigned, remove it from the Transport Order first. The selected route must also be allowed for the related customer. |
| **Reschedule Date/Time** skips a request | The request is already **Assigned** to a Transport Order. Remove it from the order first if it must be changed as a request. |
| **Show Route** fails | Check shipper and consignee map locations, coordinates, and map provider setup. |
| Distance or duration is empty | Configure a map provider and verify that both route endpoints can be geocoded. |
| Requests from lines without **Location Code** fail | Fill **Default Map Location** on **Company Information** and make sure that Map Location has source type **Company**. |
| A drop shipment Sales Order does not create a request | Make sure the Sales Line is linked to the related Purchase Order line. |
| You cannot delete the request | Requests in **Assigned** status must be removed from the Transport Order first. |

## Related

- [Source Documents](source-documents.md)
- [Transport Request Planning](transport-request-planning.md)
- [Transport Order](transportorder.md)
- [Transport Request Load Planning](loadmanagement.md)
- [Truck Load Management](truckloadmanagement.md)
