---
title: "Warehouse Documents"
description: "Create and review warehouse shipments and warehouse receipts from a Released Transport Order."
---

# Warehouse Documents

Use **Create Warehouse Documents** when warehouse work should be created from a Transport Order.

Shipper TMS can create:

- warehouse shipments for source lines that require shipment handling,
- warehouse receipts for source lines that require receipt handling.

![Warehouse document actions on a Transport Order](resources/warehouse-documents/screenshot-warehouse-document-actions.png)

## Before you start

1. The Transport Order must be **Released**.
2. The order must contain Transport Requests.
3. Source documents must be eligible for warehouse shipment or receipt creation.
4. Business Central warehouse setup must require warehouse documents for the relevant location.

## Supported source lines

| Result | Supported source lines |
|---|---|
| Warehouse Shipment | Sales Order, Purchase Return Order, outbound Transfer Order |
| Warehouse Receipt | Purchase Order, Sales Return Order, Transfer Order with goods in transit |

A Purchase Return Order or a Sales Return Order can create its warehouse document from a Transport Request containing only that return.

### Transfer orders

For a transfer with an in-transit location, use **Create Warehouse Documents** on the Released Transport Order at each warehouse stage.

1. At dispatch, the **Transfer-from** location must have **Require Shipment** enabled. TMS creates a Warehouse Shipment for the trip's allocated quantity, up to the unshipped quantity still available for warehouse handling.
2. Post the transfer shipment. If the **Transfer-to** location has **Require Receive** enabled, run **Create Warehouse Documents** again to create the Warehouse Receipt for the trip's shipped quantity that is still in transit and available to receive.

For example, on the first run for a trip covering 12 units, 7 might already be in transit and 5 still awaiting shipment. If both locations require warehouse documents, the same run can create a receipt for up to 7 at the destination and a shipment for up to 5 at dispatch. An open Warehouse Receipt already covering 3 of the 7 leaves at most 4 for the new receipt. Before the first transfer shipment posts, the available receipt quantity is zero.

For a **Direct Transfer** with **Direct Transfer Posting** set to **Direct Transfer**, Business Central posts the whole order in one operation. To use a warehouse shipment, allocate every item line in full to a single shipment and use a destination with **Require Receive** turned off. TMS stops creation if the selected grouping or another warehouse document splits the direct transfer. Posting completes the receipt as part of the direct transfer.

## Choose how shipments are grouped

In **Shipper TMS Setup → Transport Orders**, select **Warehouse Shipment Grouping** before creating warehouse documents:

| Value | Result |
|---|---|
| **By Transport Request** | Keeps the existing request-based shipment creation. This is the default for new and existing companies. |
| **By Transport Order and Location** | Creates one Warehouse Shipment for each shipping **Location Code** in the Transport Order, containing the eligible outbound quantities from all its Transport Requests. |

For example, a Transport Order with seven requests shipping from location A and three from location B creates two warehouse shipments in the grouped mode. Requests belonging to another Transport Order are not included.

A customer extension can exclude a Transport Request from warehouse shipments in either mode. If two requests allocate 4 and 6 units of the same sales line and the extension skips the first request, only the remaining 6 units are considered for shipment.

The grouped mode uses the source sales or purchase line's **Location Code**, or the transfer line's **Transfer-from Code**. The location must require shipment handling, and the request's shipper must be a location. A loading stop omitted from the route because of **Ignore for Transport** does not exclude that request's outbound quantities. Repeated route lines for the same request do not add its quantities again.

Each source order line remains identifiable. If several requests in the same Transport Order contain parts of the same source line, their quantities are added together for the warehouse line. Only the quantities allocated to this Transport Order are requested, subject to the quantity still available for warehouse shipment. Different orders are not combined into an anonymous item total.

This setting changes Warehouse Shipments only. **Warehouse Receipt Grouping** controls inbound documents independently. The supported source document types remain the same.

## Choose how receipts are grouped

In **Shipper TMS Setup → Transport Orders**, select **Warehouse Receipt Grouping**:

| Value | Result |
|---|---|
| **By Transport Request** | Creates receipts separately by request. Eligible purchase and transfer quantities in the same request can share a receipt at the same receiving warehouse. This is the default for new and existing companies. |
| **By Transport Order and Location** | Each run creates one Warehouse Receipt per receiving **Location Code**, containing the newly eligible inbound quantities from the Transport Order's requests. |

For example, four requests with Purchase Order lines received at location A create one receipt in the grouped mode. If some source lines are received at location B, those lines create a second receipt. Different Transport Orders always receive separate documents.

The grouped mode uses the Purchase Order or Sales Return Order line's **Location Code**, or the transfer line's **Transfer-to Code**. That location must require receipt handling. Purchase Order requests are eligible regardless of their consignee type or delivery address; Sales Return Order requests must have a location as consignee. A warehouse stop omitted because of **Ignore for Transport** does not exclude the request. Repeated route lines do not count its quantities twice.

Parts of the same source line allocated to several requests are combined into one warehouse receipt line, with the contributing requests retained in **Transport Allocations**. Different source lines remain separate. Only the positive quantities allocated to this Transport Order are requested, subject to the source quantity still available for warehouse receipt.

Shipment and receipt grouping are independent. You can group inbound receipts for a truck while keeping outbound shipments separate by request, or use the opposite combination.

## Create warehouse documents

1. Open the [Transport Order](transportorder.md).
2. Confirm the order status is **Released**.
3. Choose **Create Warehouse Documents**.
4. Confirm when prompted. If linked warehouse documents already exist, the action checks whether another transfer receipt is due.
5. Open **Warehouse Shipments** or **Warehouse Receipts**.
6. Process the warehouse documents according to your warehouse workflow.

A customer extension can copy information such as the vehicle number from the Transport Order into additional fields on each new warehouse shipment or receipt header. This works in both grouping modes.

Expected result:

- Warehouse shipments are created for eligible outbound source lines according to **Warehouse Shipment Grouping** and the relevant location's shipment-handling setup.
- Warehouse receipts are created according to **Warehouse Receipt Grouping**. In request mode, Sales Return Orders use the unloading location and Purchase Orders use each source-line **Location Code**. Grouped receipts use each source-line **Location Code** for both source types. Transfers use the **Transfer-to** location in either mode. The relevant location must require receipt handling.
- Purchase Order receipt creation remains independent of the Transport Request's consignee type or delivery address. Sales Return Order requests require a location as consignee.
- Existing warehouse work counts even when someone created it directly from a sales, purchase or transfer document. In either grouping mode, the new quantity is limited to the part of the transport allocation still available for warehouse handling. Once open warehouse lines cover the whole available quantity, that source line produces no additional document.

Only request lines with a positive **Qty. to Transport**, including a positive quantity in the base unit of measure, are processed. A zero allocation creates no warehouse demand. If no positive allocation passes the source-line checks, the action creates no new warehouse document. For example, a source order with 50 units outstanding and a request allocation of zero does not create a warehouse line for those 50 units.

For Purchase Orders and Sales Return Orders that were already partly received, the new warehouse receipt keeps the earlier **Qty. Received** and adds the selected transport quantity to it when calculating **Quantity**, up to the source total. Earlier receipts are therefore not deducted from the selected transport quantity again. For example, an order for 100 units with 10 already received and a new request for 90 produces **Quantity = 100**, **Qty. Received = 10**, and **Qty. to Receive = 90**. A request for only 20 instead produces **Quantity = 30** and **Qty. to Receive = 20**.

For grouped receipts, **Transport Allocations** records only the new work selected for this Transport Order. In the last example, the allocation starts at **Quantity = 20** and **Qty. Received = 0**; the 10 units received before this trip are not assigned to its requests. Receiving 5 units on the new receipt changes that allocation's **Qty. Received** to 5, even though the warehouse receipt line has 15 units received in total.

![Warehouse document created from Transport Order](resources/warehouse-documents/screenshot-warehouse-document-created-from-transport-order.png)

## Open warehouse documents from the Transport Order

Use the corresponding action on the Transport Order to review existing warehouse work or its posted history:

| Action | Documents opened |
|---|---|
| **Warehouse Shipments** | Linked unposted Warehouse Shipments |
| **Warehouse Receipts** | Linked unposted Warehouse Receipts |
| **Posted Warehouse Shipments** | Linked Posted Warehouse Shipments |
| **Posted Warehouse Receipts** | Linked Posted Warehouse Receipts |

Each posted-document action is enabled only when at least one posted document of that type is linked to the current Transport Order and you have permission to read it. The actions do not depend on its status. A new order with no number has all four viewing actions disabled; an action also remains disabled when you cannot read that document type. One linked document opens directly, while several open in a list filtered to the Transport Order. After partial posting, the unposted and posted documents can both be reviewed through their respective actions.

The available actions are refreshed when you change or refresh the current Transport Order, return to its card, or complete **Create Warehouse Documents**.

## What the warehouse user sees

After the action succeeds, warehouse users continue in standard Business Central warehouse pages:

| Created document | Warehouse user does next |
|---|---|
| **Warehouse Shipment** | Pick, pack, and ship the outbound goods according to the warehouse process |
| **Warehouse Receipt** | Receive and put away inbound goods according to the warehouse process |

The Transport Order remains the transportation document. The warehouse shipment or receipt remains the warehouse execution document.

A grouped shipment is one document for loading the truck at that warehouse. Orders and recipients remain identifiable, so warehouse users can still keep customers' goods on separate pallets. The grouping setting does not determine pallet packing or guarantee one Warehouse Pick; picking follows the Business Central warehouse workflow.

A grouped receipt is one inbound document for the Transport Order at that warehouse. Source orders remain identifiable. The setting does not guarantee a single put-away document or change the warehouse's receiving, item-tracking, or Logistic Units workflow.

Grouped shipments and receipts retain their **Transport Order No.** link and leave the header's **Transport Request No.** blank because the document can cover several requests. Use the line's **Transport Allocations** drilldown to review its contributing requests, request lines, and quantities. The same drilldown is available on posted warehouse shipment and receipt lines.

With **By Transport Request**, a receipt keeps its request number on the header. New transfer receipt lines also record the request lines and quantities they cover in **Transport Allocations**. This lets TMS calculate how much still needs a receipt when the same transfer ships in parts. On older request-based receipts without those entries, TMS uses the request number on the header and the quantities on the warehouse lines for the same transfer source. These receipts need no migration.

An older receipt may identify only the request when several shipments for the same transfer line are still in transit and at least one shipment includes goods outside that request's share. If more receipt work is available, TMS cannot tell which shipment the old receipt covered. Use **Create Whse. Receipt** on the Transfer Order for the remaining quantity.

In **Transport Allocations**, choose **Transport Order No.** to open the current or posted Transport Order. Choose **Transport Request No.** to open the current request. If the request has moved to history, its number opens the related posted Transport Order; there is no separate posted request card. If the referenced document is no longer available, the page displays a message.

For partial shipments or receipts, the live allocations show their original quantity and the quantity already shipped or received for the current transport allocation; posted allocations show the quantity included in that posting. When one source line belongs to several requests, partial posting uses the allocations in request-number and request-line order. This attributes the handled quantity to requests; it does not select physical pallets.

You can reduce the quantity to ship or receive. For a line with **Transport Allocations**, posting more than its remaining allocation is blocked. Deleting a live warehouse shipment or receipt line removes its live allocation detail and keeps the allocation history of earlier postings.

Allocation processing applies to lines that have allocation entries on a document linked to a Transport Order. A line without entries, including one added manually to a grouped document, follows standard warehouse processing without an additional TMS allocation limit or request-allocation history.

## What happens if documents already exist

When the Transport Order already has a linked open or posted warehouse document, **Create Warehouse Documents** checks for transfer quantities still in transit that need a new receipt. In either grouping mode, run it again after another partial transfer shipment posts or after an open receipt created elsewhere releases quantity. If no additional transfer receipt is due, the action opens the first available type of linked document. It looks for Warehouse Shipments first, followed by Warehouse Receipts, Posted Warehouse Shipments and Posted Warehouse Receipts.

For example, if 4 of 10 allocated units ship, the trip can create a receipt for 4. After the other 6 ship, the next run can create a receipt for 6, whether the first 4 are awaiting receipt or have already been received. If an open receipt created directly in Business Central already covers 2 of the remaining 6, the trip can create a receipt for up to 4. If the direct receipt later releases its 2 units while they are still in transit, a further run can cover those 2.

Changing **Warehouse Shipment Grouping** or **Warehouse Receipt Grouping** applies to future document creation. It does not combine existing documents, rebuild their lines, or add allocations to documents created before these features. Review the complete Transport Order before creating warehouse documents; running the action again after adding requests does not extend existing shipments or receipts.

The quantity correction applies to newly created receipts. Existing receipts created with a reduced quantity are not recalculated by updating the extension or repeating this action; review and correct those documents separately before posting.

When a linked Warehouse Shipment or Warehouse Receipt is posted, each newly created posted document keeps the Transport Order reference and any Transport Request reference from its header. A grouped document retains its request detail through the line allocations. This also applies to partial postings. If only linked posted documents remain and no transfer quantity is available for a new receipt, **Create Warehouse Documents** opens the posted documents. **Warehouse Shipments** and **Warehouse Receipts** continue to show unposted documents only.

Use **Posted Warehouse Shipments** or **Posted Warehouse Receipts** to open the corresponding history directly, including while an unposted warehouse document still exists.

Posted shipments created before their transport-reference support may have empty references; updating the extension does not restore those references automatically. Receipt posting already preserves its header references. Undoing a shipment or receipt preserves its posted warehouse history, so a linked posted document can still stop this action after undo.

For a posted shipment or receipt line with transport allocations, undo adds negative allocation entries to the posted correction while retaining the original entries. If the original live warehouse line still has its allocations, their remaining quantity is restored. If Business Central would instead increase another warehouse line with transport allocations, undo is blocked and rolled back so it cannot add quantities to another planned load. The same protection applies when undoing an older document without allocations would change a current line that has them.

## Troubleshooting

| Problem | What to check |
|---|---|
| **Create Warehouse Documents** is unavailable | The Transport Order must be **Released**. |
| A **Posted Warehouse** action is unavailable | Check that the Transport Order has a number, a posted warehouse document of that type is linked to it, and you have read permission for that document type. Refresh or return to the card after posting. Shipment and receipt availability are checked separately. |
| No shipment is created | The request's shipper must be a location. Check shipment-handling setup for the loading location in request mode or the source-line Location Code in grouped mode, and confirm the source line is still eligible. |
| No receipt is created for a Sales Return Order | The consignee must be a location. Check receive-handling setup for the unloading location in request mode or the source-line Location Code in grouped mode, and confirm the source line is still eligible. |
| No receipt is created for a Purchase Order | Check **Location Code** on the source purchase line and its receive-handling setup. The source line must still be eligible for warehouse receipt. |
| A warehouse action reports a different unit or quantity per unit of measure on a request line | Check the item unit and its conversion factor on the source document line. An older request can have a different saved unit or factor even when its base quantity looks correct. Recreate the affected active request line from its source and verify **Qty. to Transport** before retrying. |
| A transfer line does not create a shipment | Check **Require Shipment** at **Transfer-from**, the released transfer, the quantity assigned to the trip, and the unshipped balance still available after other Warehouse Shipments. |
| A transfer line does not create a receipt | Check **Require Receive** at **Transfer-to**, the transfer shipment allocated to this trip, the quantity still in transit, and existing receipt lines. |
| A source document reports that part of the quantity is already covered by warehouse work | Check the source line's open Warehouse Shipments or Receipts, including documents linked to a Transport Order. If the proposed line exceeds the remaining quantity, TMS stops it before insertion. For a direct **Create Whse. Receipt** action, also review the new receipt header. BC may already have saved it with no lines. |
| Existing documents open instead of new ones | Check the quantity still in transit for this trip and the quantities already covered by open receipts. Another receipt can be created when more allocated goods ship or existing warehouse work releases quantity. |
| Several shipments are created for the same warehouse | Check **Warehouse Shipment Grouping** before initial creation. Changing the setting does not merge existing documents. |
| Several receipts are created for the same warehouse | Check **Warehouse Receipt Grouping** and when the receipts were created. In grouped mode, new transfer quantities becoming eligible on later runs can produce additional receipts at the same warehouse. |
| A grouped shipment or receipt has no Transport Request No. in its header | This is expected. Use **Transport Allocations** on its lines to see the contributing requests. |
| A manually added warehouse line has no Transport Allocations | Standard warehouse processing applies to that line. TMS does not create request-allocation history or impose an allocation limit when it has no allocation entries. |
| Transport Allocations closes with a license error for Table Execute | Update Shipper TMS to a build that includes execution rights for both allocation tables. Access to the allocation records still requires the applicable TMS data permissions and license. |
| A receipt allocation's Qty. Received is less than the warehouse line's Qty. Received | Allocations track only quantities received for this Transport Order. Earlier source receipts remain warehouse history and are not included in the allocation. |
| Undo reports that it would change another transport allocation | Another warehouse shipment or receipt line with transport allocations would be changed by the undo. Review that document with the planner before retrying; the failed undo leaves the documents unchanged. |
| Quantities are lower than expected | Business Central warehouse logic uses outstanding warehouse quantities, not the original source quantity. |

## Related

- [Transport Order](transportorder.md)
- [Source Documents](source-documents.md)
- [Reports and Documents](reports.md)
