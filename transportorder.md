---
title: "Transport Order"
description: "Use Transport Orders to plan and execute trips, inspect cargo by logistic unit, customer, drop, or item, review quantities and weights, and manage charges, warehouse documents, telematics, and posting."
---

# Transport Order

A **Transport Order** is the execution document in Shipper TMS.

Use it to define the actual trip:

- which carrier executes it,
- which vehicle and driver are assigned,
- which stops are visited,
- which requests are on the load,
- which charges and documents belong to the trip.

Use **Customer Stop Planning** on an Open Transport Order when the dispatcher needs to review or adjust the route at customer-stop level. See [Customer Stop Pre-Planner](customerstoppreplanning.md).

![Transport Order with route and assignments](resources/transportorder/screenshot-transport-order-route-assignments.png)

## Before you start

Make sure that:

- [TMS Setup](setup.md) has **Transport Order Nos.** and **Default Mode of Transport** filled.
- At least one [Transport Request](transportrequest.md) is **Released** if you are creating an order from demand.
- The order is **Open** while you change requests, route stops, carrier, vehicle, driver, distance, or optimization.
- Map provider setup is complete if you calculate distance, duration, or show the route.
- Carrier rates and rate-type mapping are configured before you use [Carrier Selection](carrierselection.md).
- Warehouse locations require shipment or receipt documents before you use [Warehouse Documents](warehouse-documents.md).

## What lives on a Transport Order

A Transport Order can contain:

- one or more [Transport Requests](transportrequest.md),
- route stops,
- cargo details with packing, source documents, quantities, and weights,
- vehicle and carrier assignments,
- capacity totals,
- warehouse document links,
- transport charges and charge assignments,
- telematics publication links,
- execution entries.

## Cargo details

**Cargo Details**, between **Route Stops and Actions** and **Totals**, answers what this Transport Order carries, how it is packed, which documents it comes from, and where it will be unloaded. It includes both packed goods and quantities that have not been packed.

The section shows the positive **Qty. to Transport** from the assigned [Transport Requests](transportrequest.md). Each request contributes its cargo once, even when it has both a loading and an unloading route line. A service stop without a Transport Request does not add goods to the list.

Cargo Details is read-only. Change quantities in the Transport Request or source document and change packing through Logistic Units, then refresh the view. Choosing a grouping does not change the cargo, packing, assignments, or route.

### Choose a view

The four view actions are directly at the top level of the section's action menu, alongside **Refresh**. The active view's action is unavailable because that view is already selected.

| View | Structure | Use it to |
|---|---|---|
| **By Logistic Units** | Outer logistic unit → nested units → goods | Inspect pallets, boxes, and their contents |
| **By Customer** | Customer → source document → goods | Review everything being transported for a customer |
| **By Drop** | Unloading route line → source document → goods | Review what is due at each drop in route order |
| **By Item** | Item + variant + unit of measure → contributing rows | See the quantity and weight of each product across the order |

**By Drop** is the initial view. Your selection stays active while the page remains open. All four views describe the same cargo and retain the same overall net and gross weights.

Expand or collapse rows to move between an overview and individual goods. Group rows contain their subtotals; the last **Total cargo** row contains the overall total. The tree's order is determined by the selected view, rather than by sorting column headings.

### By Logistic Units

This view follows the packing hierarchy, for example pallet → box → item. It includes the parent units needed to show where the order's goods are packed. Goods belonging to other transport orders are not added merely because they share a parent unit.

One request line can appear under several logistic units. If only part of its transported quantity is packed, the remaining quantity appears under **Unpacked**. A quantity subtotal on a logistic unit represents its goods in the displayed unit of measure; it is not a count of pallets or boxes.

Only this view shows the full packing tree. In the other three views, **Unit No.** remains available on the detail rows.

### By Customer

Goods are grouped by the customer number on the Transport Request. Shipper TMS uses the consignee when the consignee is a customer; otherwise it uses the shipper when the shipper is a customer. This also covers customer collections and returns.

Requests without a customer on either side appear under **Without customer**. Purchase or transfer cargo therefore remains visible. This view does not use the bill-to customer or treat a warehouse as a customer.

Within each customer, goods are grouped by source document type and number. The same customer can have several documents and delivery addresses in one group; use **By Drop** when the unloading stops need to remain separate.

### By Drop

A *drop* in this view is a specific unloading line in **Route Stops and Actions**. Groups follow the route's **Sequence**; lines with the same sequence retain their line-number order. Each drop then shows its source documents and goods.

Each request uses its first unloading line in route order and contributes its cargo once. Separate unloading lines for different requests remain separate groups even when they have the same customer or address. The view does not merge them into a single destination. After changing the route sequence, refresh the order to see the revised drop order.

Requests without an unloading route line appear last under **No unloading stop**. For example, a warehouse point can be omitted from the route by its transport settings. Its absence does not remove the request's cargo from the total.

### By Item

Goods are grouped by the combination of **Item No.**, **Variant Code**, and **Unit of Measure Code**. The group heading identifies the item and any variant. Expand it to see the contributing source rows and their logistic units.

The same item in **PCS** and **BOX** forms separate groups. Different variants also remain separate. This view does not convert different quantity units into one base unit. Quantities with the same item, variant, and unit can be totalled across documents and customers.

### Read the columns and open related records

| Column | Meaning |
|---|---|
| **Contents** | Name of the group, logistic unit, or goods |
| **Unit No.** | Logistic unit containing the goods; choose the number to open its card |
| **Item No.** | Transported item |
| **Source No.** | Exact source document for the cargo; choose the number to open the document |
| **Customer Name** | Customer identified from the request's consignee or shipper |
| **Stop Description** | Unloading stop and its route sequence, or **No unloading stop** |
| **Quantity** and **Unit of Measure Code** | Quantity assigned for transport, in the unit saved on the request |
| **Net Weight** and **Gross Weight** | Weights for that transported quantity, in the base weight unit shown in the captions |
| **Packing** | **Not determined** when the goods cannot be assigned to specific logistic units unambiguously |

Additional columns include **Variant Code**, **Source Description**, and **Request No.**; these are hidden by default.

**Source No.** opens the referenced document, if it still exists, rather than positioning on a particular document line. After posting, it can refer to a posted shipment, receipt, or another posted source. This may differ from **Source Documents** on the route, which can keep the original order number. See [Source document numbers](#source-document-numbers).

### Quantities, weights, and totals

**Quantity** is the portion assigned for transportation, which can be smaller than the source order quantity. Several rows for the same item or document can represent different logistic units, an unpacked remainder, or separate request allocations.

Quantity subtotals are shown only when the contributing rows share one unit of measure. For mixed units, the quantity subtotal is blank, while both weight subtotals remain available. Zero values can also appear blank in the detail grid. Grouping does not turn item quantities into a count of logistic units.

Net and gross weights come from the saved Transport Request line values. When a line is divided between packing units and an unpacked remainder, those portions receive proportional shares of its weight. Rounding preserves the request's overall totals.

For example, a request carries **100 PCS**, with **200 kg net** and **220 kg gross**. If 60 PCS are assigned to one pallet and 40 PCS remain unpacked, Cargo Details shows:

| Portion | Quantity | Net weight | Gross weight |
|---|---:|---:|---:|
| Goods in the pallet | 60 PCS | 120 kg | 132 kg |
| Unpacked goods | 40 PCS | 80 kg | 88 kg |
| **Total cargo** | **100 PCS** | **200 kg** | **220 kg** |

These are the request's cargo weights. The separate tare of physical pallets, boxes, or containers is not added. A logistic unit subtotal covers only this order's goods shown below it, so it can differ from the full physical weight on the unit's card. Parent units and group subtotals are not counted again in the overall total.

The Transport Order **Totals** section repeats the same **Total Net Weight** and **Total Gross Weight** shown by **Total cargo**. They update together. An empty cargo list gives zero for both fields.

These totals describe all cargo assigned to the trip. Completing a stop does not by itself subtract its cargo, and the totals do not show the goods currently on board. They can also differ from **Max Plan Weight**, which represents the maximum planned load between route stops. See [Weights and units of measure](transportrequest.md#weights-and-units-of-measure) for the source of request weights.

### Refresh and resolve packing issues

Switching views reorganizes the cargo already loaded in the section. Choose **Refresh** to reread the current requests, route, and packing after changes made elsewhere. The section also reloads when the Transport Order page refreshes and after you return from a logistic unit card opened from **Unit No.** The selected view is retained.

If the packing records cannot identify which units carry the transported quantity, the goods and their weights remain included:

- **By Logistic Units** places them under **Packing not determined**.
- The other views keep their normal customer, drop, or item grouping and show **Not determined** in **Packing**.
- A group or the overall total can carry the same indicator when it contains affected goods.

Possible causes include a missing logistic unit, packing quantities that exceed the request's allocated quantity, or a packed source line allocated to more than one request. Review the corresponding requests and packing records, correct the quantities or assignments through their normal pages, then choose **Refresh**. The view does not guess a physical allocation or repair the underlying records.

## Source document numbers

For sales, purchase, and transfer orders, **Source Documents** on the route keeps the original order number after shipment or receipt posting. Partial shipments or receipts from the same order appear under that single order number.

Choose **Source Documents** to select an available group:

| Source order | Available document types |
|---|---|
| Sales | Sales Order, Posted Sales Shipment, Posted Sales Invoice |
| Purchase | Purchase Order, Posted Purchase Receipt, Posted Purchase Invoice |
| Transfer | Transfer Order, Posted Transfer Shipment, Posted Transfer Receipt, Posted Direct Transfer |

Only groups containing documents are offered. Labels show **Sales Order** or **Posted Purchase Invoice** for one document, and **Sales Orders (2)** or **Posted Purchase Invoices (2)** for two. Counts refer to distinct documents. A single available group opens directly; within a group, a single document opens as a card and multiple documents open in the corresponding standard list.

The groups cover the original orders represented by the current Transport Request or selected requests, and include all related posted documents for those orders, including partial and prepayment invoices. A combined invoice appears once; its other orders and their documents are not added. Existing orders remain available alongside their posted documents during partial posting.

An invoice used as the request's source keeps its invoice number and is not expanded into all orders on that invoice. Other posted sources without an original order reference also keep their own document numbers. See [source documents after posting](source-documents.md#source-documents-after-posting) for the complete selection rules.

## Statuses

| Status | Meaning |
|---|---|
| **Open** | The order can be edited and planned |
| **Released** | The order is ready for execution and warehouse document creation |
| **In Progress** | The trip is underway and can be posted |

Allowed status movement is:

```text
Open -> Released -> In Progress
Released -> Open
In Progress -> Released
```

Posting is not a live status change. When you choose **Post**, Shipper TMS creates a **Posted Transport Order** and removes the live order from the active Transport Orders list.

Use **Reopen** when you must change planning data. Use **Return to Released** when execution started but the trip must be paused or corrected before posting.

Removing a request or route stop through planning tools or the API requires an **Open** order. Removing a request's loading or unloading line removes the matching route line and returns the request to **Released** for planning again.

## How requests get into the order

Use one of these methods:

- **Add Transport Requests** from the Transport Order,
- **Assign to Transport Order** from the Transport Request,
- **Create Transport Orders by Route** from a selected set on the Transport Requests list,
- [Transport Request Load Planning](loadmanagement.md),
- [Truck Load Management](truckloadmanagement.md),
- [Driver Load Management](driverloadmanagement.md),
- [Visual Scheduler](visualscheduler.md),
- **Create Transport Order** from a supported source document.

When a request is added, Shipper TMS creates the related load and unload route lines automatically.

When you use **Create Transport Order** on a source document or a selected document list, Shipper TMS creates one Transport Order for the action run and includes all eligible Transport Requests in that order. If **Create Transport Requests Before Transport Orders** is enabled in [TMS Setup](setup.md), missing Transport Requests are created first in **Released** status, and existing **Open** requests are released and included. If the setting is disabled, only existing **Released** requests are used, and **Open** requests must be released manually.

This source-document action is a fast creation flow. It does not split or filter requests by route, transportation conditions, or vehicle capabilities. Create a Transport Order manually when those factors must drive which Transport Requests are selected.

### Check capacity when assigning requests

When you choose **Assign to Transport Order** from a Transport Request or the Transport Requests list, **Select Transport Order** shows Open orders and the cargo you are assigning. The available weight, volume, and footage columns appear when their corresponding controls are enabled in TMS Setup.

For each positive vehicle limit, the available value is the limit minus the total loading quantities already assigned to that order. A fully allocated limit displays **0**; an exceeded limit displays a negative value. If the selected cargo requires more than the available amount, that value is highlighted, including zero and negative balances. Cargo that exactly fits the remaining amount has no warning.

A blank available value means no limit is configured for that dimension. A zero requested amount does not trigger a warning for that dimension. The highlight helps you choose an order; it is not an assignment block, and release checks apply separately.

### Create one order per route

From the **Transport Requests** list, select the requests to plan and choose **Create Transport Orders by Route**. The command groups eligible requests by **Route No.**, creates one Transport Order for each distinct route, and copies the route onto the order automatically.

The action includes unassigned **Released** requests that have a **Route No.**. The confirmation shows the count for each route and lists skipped requests, including requests with a blank route, Open requests, and requests already assigned to an order. If all selected requests are skipped, the action creates no orders.

Requests for the same route go on one order even if their geographic zones differ. The order receives a **Geographic Zone Code** when every request in its group has the same nonblank zone. Otherwise the order's zone is blank.

This route-consistency guarantee applies to orders created by **Create Transport Orders by Route**. Other assignment methods retain their existing behavior, so review route compatibility when adding requests to an existing order.

## How to work in this window

1. Keep the order **Open** while you are planning.
2. Fill or review **Carrier**, **Vehicle**, and **Driver**.
3. Choose **Add Transport Requests** when you need to add released requests.
   The selected requests are added to the order and route lines are rebuilt.
4. Review **Route Stops and Actions** and [Cargo Details](#cargo-details).
   Use **By Drop** to check deliveries, **By Logistic Units** to check packing, and **By Customer** or **By Item** to review totals across the load.
5. Use **Get Transport Time & Distance** to calculate distance and duration.
   Distance and duration are stored on the order when the map provider returns a route.
6. Use **Show Route** to review the route visually.
7. Use route optimization only after the stop list is complete enough to optimize.
   Optimization can reorder stops, so review the result before releasing.
8. Use [Carrier Selection](carrierselection.md) if you need to compare carrier rates.
   The selected carrier is written back to the order. If automatic charge creation is enabled, charge lines can also be created.
9. Review [Transport Charges](transport-charges.md) if the order carries cost or re-billing lines.
10. Release the order when planning is complete.
    The status changes to **Released**. Most planning fields become protected.
11. Create [Warehouse Documents](warehouse-documents.md) if the warehouse process requires them. **Warehouse Shipment Grouping** and **Warehouse Receipt Grouping** in TMS Setup independently select one document per warehouse for the whole Transport Order, or preserve request-based documents.
    For a transfer through an in-transit location, post the Warehouse Shipment at **Transfer-from Code**, then run **Create Warehouse Documents** again on the Released Transport Order to create the Warehouse Receipt at **Transfer-to Code**. A partial shipment makes only the shipped quantity allocated to this trip available for receipt.
12. Print the required documents.
13. Publish to telematics if your carrier uses a connected provider.
14. Move the order to **In Progress** when execution starts.
    The order becomes ready for execution updates and posting.
15. Post the order when the trip and financial prerequisites are complete.
    The live order is removed and a [Posted Transport Order](posted-transport-orders.md) is created.

If you need to change route, resources, requests, or charges after release, reopen the order first.

When **Control Logistic Units** is enabled, **Planned No. of Logistic Units** in **Route Stops and Actions** shows the load remaining after each stop. It is highlighted when that row exceeds the vehicle's positive logistic unit limit. Rows within the limit, including a zero load after unloading, use the normal style. After changing quantities or the vehicle limit, refresh the page to update the indication; a zero limit means no limit.

**Route Optimization** accepts up to **10 distinct delivery points** whose route lines are selected for optimization. Repeated lines for the same delivery point count once. The limit is checked before requesting distances. A fixed start or end keeps its position but contributes to the distance or duration used to choose the delivery order.

Google Maps and Azure Maps distance requests are divided automatically when needed. If a required calculation fails, the new delivery order is not applied; correct the reported problem and retry. This does not change the separate **Route Sequence Optimization** action.

## Key actions

| Action | Typical status | Result |
|---|---|---|
| **Add Transport Requests** | **Open** | Adds released unassigned requests and rebuilds route stops |
| **Create Transport Orders by Route** | Selected requests are **Released**, unassigned, and have a **Route No.** | Creates one Open order per distinct route in the eligible selection |
| **Carrier Selection** | **Open** | Compares carrier costs and can apply the selected carrier |
| **Create Warehouse Documents** | **Released** | Creates documents for eligible allocations. A repeat run can create a transfer receipt for newly available in-transit quantities or open an existing linked document. |
| **Posted Warehouse Shipments** | Any status, when linked posted shipments exist | Opens the posted warehouse shipments for this Transport Order |
| **Posted Warehouse Receipts** | Any status, when linked posted receipts exist | Opens the posted warehouse receipts for this Transport Order |
| **In Progress** | **Released** | Starts execution and prepares the order for posting |
| **Post** | **In Progress** | Moves the order to posted history |

### Route and timing

| Action | Use it for |
|---|---|
| **Get Transport Time & Distance** | Calculate route distance and duration |
| **Show Route** | Display the route on a map |
| **Route Optimization** | Optimize stop order |
| **Route Sequence Optimization** | Reorder stops by Route Sequence |
| **Loads Optimization** | Reorder load sequence |
| **Scheduled Time Optimization** | Rebuild timing across the route |

### Execution and resources

| Action | Use it for |
|---|---|
| **Carrier Selection** | Compare carriers and apply the selected carrier |
| **Create Warehouse Documents** | Build warehouse shipment or receipt documents from a Released order; the two grouping choices independently follow TMS Setup |
| **Posted Warehouse Shipments** | Review linked posted warehouse shipments, including partial shipments |
| **Posted Warehouse Receipts** | Review linked posted warehouse receipts, including partial receipts |
| **Release** | Move the order from Open to Released |
| **Reopen** | Move the order from Released back to Open |
| **In Progress** | Start execution |
| **Return to Released** | Move the order back from In Progress |
| **Post** | Post the trip and move it to history |

The two **Posted Warehouse** actions are enabled independently when a posted document of that type is linked to the current Transport Order and you have permission to read it. They are available in any order status. All four warehouse viewing actions remain disabled for a new order without a number, and each action is disabled when its document type cannot be read. One linked document opens directly; several open in a list filtered to this Transport Order. **Warehouse Shipments** and **Warehouse Receipts** continue to open unposted documents, so both stages can be reviewed after partial posting.

Availability is refreshed when you switch or refresh the current Transport Order, return to its card, or complete **Create Warehouse Documents**.

### Distribute cargo to compartments

On an **Open** Transport Order, choose **Load Distribution** in **Vehicle Compartments** to assign requests that do not yet have a compartment. Valid existing assignments stay in place. The action checks transportation conditions and the enabled weight, volume, footage, and logistic unit limits, then places each whole request in one suitable compartment. A zero capacity means that dimension has no limit.

If an existing assignment refers to a missing compartment, has incompatible conditions, or exceeds an enabled capacity limit, correct the reported problem before running the action again. Requests that do not fit remain unassigned and appear in the result message with a reason. Requests without a loading stop and independent cargo stops require manual compartment assignment; empty service stops are skipped.

Capacity is calculated from the sum of loading quantities assigned to each compartment. Space is not reused automatically after unloading later in the route. For example, two requests of 8 logistic units fit into two compatible compartments of 8 units each; one request of 12 units cannot be split automatically between those compartments.

### Telematics

If the carrier is connected to a telematics setup, the order can show actions such as:

- **Publish to Telematics**,
- **Cancel Telematics Dispatch**,
- **Refresh from Telematics**,
- **Sync Execution Facts**,
- **Show Location**,
- **Telematics Dispatches**,
- **Telematics Links**.

### Documents

Available print actions include:

- **Loading Manifest**,
- **Email Loading Manifest**,
- **Packing List**,
- **Bill Of Lading**,
- **Delivery Note**,
- **Summary Delivery Notes**,
- **Returns**,
- **CMR Blank**.

## Posting requirements

Before you post the order, Shipper TMS checks these hard requirements:

1. The Transport Order status is **In Progress**.
2. The order contains transport lines.
3. Every transport charge line still has an active source link when a source link is required.
4. Source-linked sales, transfer, and Purchase Order charge lines are posted. An active charge linked to an existing open Purchase Invoice line is allowed.

An open carrier Purchase Invoice and its Transport Order can be posted in either order. If the Transport Order is posted first, its posted charge retains the Purchase Invoice-line link. When the Purchase Invoice is posted later, that link moves to the corresponding posted Purchase Invoice line without changing the posted charge amount.

If posting fails, open **Charges** first. Resolve inactive source links, missing Purchase Invoice lines, or source documents that still require posting, then try again.

Operationally, you should also review route stops, execution facts, proof-of-delivery attachments, carrier charges, warehouse documents, and printed documents before posting. These items may be required by your company process even when they are not the exact system blocker shown in the posting check.

![Transport Order posting blocker message](resources/transportorder/screenshot-transport-order-posting-blocker-message.png)

After posting, use [Posted Transport Orders](posted-transport-orders.md) for read-only history.

## Troubleshooting

| Problem | What to check |
|---|---|
| You cannot edit the order | The order must be **Open** for planning changes. Choose **Reopen** if the order is **Released**. |
| **Add Transport Requests** is unavailable | The order must be **Open**. |
| Released requests do not appear | Confirm the requests are **Released** and not already assigned to another Transport Order. |
| Assigning a request or releasing the order reports a unit-of-measure mismatch | Use the request and line numbers in the message to find the affected cargo. Recreate that active request line from its source and check the transport quantity. TMS compares both the item unit and the conversion factor saved on the source line. |
| Cargo Details shows an older packing or source arrangement | Choose **Refresh** in Cargo Details to reload the assigned cargo and packing links. |
| A cargo group has no quantity subtotal | Mixed units of measure do not produce a quantity subtotal. Zero values can also appear blank. Review the detail rows and their units. |
| Goods appear under **Packing not determined**, or **Packing** shows **Not determined** | The packing records do not identify the transported portion unambiguously. Review the linked requests and logistic units; the goods remain included in the cargo totals. |
| The same customer or address appears in several **By Drop** groups | Each group represents a separate unloading route line. Use **By Customer** to combine that customer's cargo across stops. |
| A request appears under **No unloading stop** | It is assigned to the order but has no unloading route line, for example because a warehouse point is omitted by transport settings. Its cargo remains included. |
| The same item appears in several **By Item** groups | Check the variant and unit of measure. Different variants and units are deliberately kept separate. |
| Total Gross Weight differs from Max Plan Weight or a logistic unit card | Total Gross Weight is the sum of assigned request cargo. The route maximum reflects the load between stops; a unit card can include additional goods and physical tare. |
| Grouped creation reports no eligible requests | Select at least one unassigned **Released** Transport Request with **Route No.** filled. |
| A request without a route was skipped | The other eligible route groups can proceed. Reopen the skipped request, enter its **Route No.**, and release it for a later run. |
| **Create Transport Order** is unavailable on a source document | If **Create Transport Requests Before Transport Orders** is off, the source document needs at least one existing **Released** unassigned Transport Request. If the setting is on, check that the source document still has eligible transportable quantities or an existing **Open** or **Released** unassigned Transport Request. |
| Distance or duration does not update | The order must be **Open**, the mode of transport must be filled, map provider setup must be complete, and route points must have usable map locations. |
| Carrier Selection is unavailable | Carrier Selection must be enabled in TMS Setup and the order must be **Open**. |
| Auto charge lines are not created | Check **Auto Create Charge Line**, carrier source vendor, and [Carrier Rate Type Mapping](carrier-rate-type-mapping.md). |
| **Create Warehouse Documents** is unavailable | The order must be **Released**. |
| **Posted Warehouse Shipments** or **Posted Warehouse Receipts** is unavailable | Check that the order has a number, a posted warehouse document of the selected type is linked to it, and you have read permission for that document type. The Transport Order status does not control these viewing actions. Refresh or return to the card after warehouse posting. |
| No warehouse document is created | Check the location's **Require Shipment** or **Require Receive** setting and the quantity allocated to this trip. For a transfer receipt, confirm that the shipment was posted and that an open receipt does not already cover the in-transit quantity. |
| **Post** does not complete | The order must be **In Progress**, must have transport lines, and charge lines must be linked or posted correctly. |
| A vehicle or driver cannot be assigned | Check whether the carrier, driver, vendor, or vehicle is blocked and whether fleet setup allows the assignment. |

## Good to know

- Carrier Selection is available only when the order is **Open** and carrier selection is enabled.
- Warehouse document creation is available only from **Released** orders.
- **Warehouse Shipment Grouping** and **Warehouse Receipt Grouping** apply independently when each document is created. On a repeat run, a transfer can produce another receipt for newly shipped units or for units still in transit that an open receipt has released.
- Posting is available from **In Progress** orders.
- Truck Load Management can enforce driver, conflict, capacity, and compartment checks before releasing a truck load.

## Related

- [Transport Request](transportrequest.md)
- [Carrier Selection](carrierselection.md)
- [Transport Charges](transport-charges.md)
- [Warehouse Documents](warehouse-documents.md)
- [Execution Entries](execution-entries.md)
- [Telematics](telematics.md)
- [Reports and Documents](reports.md)
- [Posted Transport Orders](posted-transport-orders.md)
