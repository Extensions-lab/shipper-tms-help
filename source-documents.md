---
title: "Source Documents"
description: "Use supported sales, purchase, transfer, and posted Business Central documents as the source of transport demand in Shipper TMS."
---

# Source documents

A **source document** is the Business Central document that creates transport demand.

Shipper TMS can create or show Transport Requests and Transport Orders from supported sales, purchase, transfer, and selected posted documents.

![TMS actions on a source document](resources/source-documents/screenshot-source-document-actions.png)

## Supported source types

| Area | Supported source documents |
|---|---|
| **Sales** | Sales Order, Sales Invoice, Sales Credit Memo, Sales Return Order, Posted Sales Invoice, Posted Sales Shipment, Posted Sales Return, Posted Sales Credit Memo |
| **Purchase** | Purchase Order, Purchase Invoice, Purchase Credit Memo, Purchase Return Order, Posted Purchase Invoice, Posted Purchase Receipt, Posted Purchase Return, Posted Purchase Credit Memo |
| **Transfer** | Transfer Order |

The exact action set depends on the document type and status.

Start transfer planning from the **Transfer Order** card. After posting, its **Posted Transfer Shipment** and **Posted Transfer Receipt** cards show the zone, route and sequence saved at posting.

## User entry points

| Entry point | Typical documents | Main Shipper TMS actions |
|---|---|---|
| Document cards | Sales Order, Purchase Order, Transfer Order, invoices, credit memos, returns, and supported posted sales/purchase documents | Create one request, open Transport Request Planning, open related requests or orders, create orders from released requests |
| Document list pages | Sales, purchase, and supported posted sales/purchase lists | Create requests or orders for selected documents in bulk and update Transportation Status |
| Posted transfer cards | Posted Transfer Shipment, Posted Transfer Receipt | Review the read-only planning fields under **Transportation** |

If your license or permissions change while a source page is open, close and reopen it to refresh the availability of **Create Transport Request** and **Create Transport Order**. In document cards, conditions such as policy, status, and eligible transport demand follow the current document.

In source document lists, these actions are available according to your TMS access, independently of the highlighted row. Select the documents and choose the action; it processes only that selection and checks document policies, status, and eligible transport demand during processing. **Not Allowed** prevents creation; a blocked source is identified by the policy check. The batch Transport Order action validates the policies of all selected sources before creating transport documents. Sources without eligible transport requests continue to follow the action's normal skip/report behavior. Access is also checked when the action is invoked.

## What Shipper TMS adds

On supported document pages, Shipper TMS adds transport fields and actions such as:

- **Transportation Status** and **Transportation Documents**,
- **Create Transport Request**,
- **Transport Request Planning**,
- **Transport Requests**,
- **Create Transport Order**,
- **Transport Orders**,
- TMS fields for route, route sequence, zone, map location, delivery schedule, and time slot where relevant.

## Create requests from a source document

Use this path when the remaining eligible lines can become Transport Requests without manual splitting.

![Create Transport Request action on Sales Order](resources/source-documents/screenshot-sales-order-create-transport-request-action.png)

1. Open the source document. Review **Geographic Zone Code**, **Route No.** and **Route sequence**. On sales, purchase and transfer orders these fields are under **Transportation** > **Route**.
2. Release the document if it is an unposted sales, purchase, or transfer document. If release creates requests for all the goods you want to move, open them with **Transport Requests**.
3. To plan the remaining eligible quantities, choose **Create Transport Request**. Open the resulting requests when prompted or use **Transport Requests** on the source document.

Expected result:

- Shipper TMS creates one or more Transport Requests for remaining eligible quantities.
- The created requests are linked to the source document.
- The source document **Transportation Status** is updated to show transport-request progress.

A new request copies the three planning values saved on its source document, including blank fields and a zero sequence. For a posted source it uses the values saved at posting. During batch creation, documents with different zones, routes or sequences produce separate requests even when they use the same addresses. [Zone and route on requests](transportrequest.md#zone-and-route-on-requests)

## Create TR or TO from selected documents

The sales and purchase source lists use the same confirmation format for **Create Transport Requests** and **Create Transport Order**, including lists of posted documents.

1. Select the documents to process and choose the action.
2. Review **Documents to process**: each entry shows the document type, number, and intended operation.
3. Review **Documents to skip** and the reason for each skipped source. If no source can be processed, the page explains why without asking for creation confirmation.
4. Confirm to continue, or cancel. Preview and cancellation do not start transport-request synchronization, creation, or release.
5. Review the actual created TR/TO numbers and the processed/skipped documents. You can then choose to open the created documents.

For TR creation, unposted sources must be **Released**. The preview explicitly shows **Status = Released** for these sources and their intended operation. Open, Pending Approval, Pending Prepayment, and other non-Released sources appear under **Documents to skip** with their actual status. A Released source can also be skipped when it has no eligible item lines or remaining quantity; the reason is shown alongside its Released status.

Existing requests may still need synchronization even when no new transportable quantity remains; the preview identifies that operation rather than treating the document as a skipped source. New requests are created only for quantities that remain eligible after synchronization. Posted sources without eligible item lines or remaining transportable quantity are shown with a skip reason.

For TO creation, the preview distinguishes existing requests to include, Open requests that will be released when the setup permits it, and missing requests that will be created first. Requests already assigned to a TO are not assigned again. An Open source document can still contribute an existing eligible TR; creating a missing TR requires the source to be Released. **Manual Only** permits use of existing eligible requests but prevents automatic creation of missing requests.

**Not Allowed** remains a blocking policy validation with the source document number; it is not silently overridden or changed into a permitted operation. Sources and eligibility are rechecked after confirmation. If the proposed TO selection has changed, refresh and run the action again.

A TO includes the **whole cargo of each included TR**. A shared TR can contain lines from source documents outside the selected list rows; the confirmation warns about this. Source selection must not be interpreted as selecting individual cargo lines from a shared request.

## Available quantities and repeat planning

Only quantities in current **Open**, **Released**, or **Assigned** Transport Requests occupy the available quantity for new planning. Deleting a request releases its quantity. Posting the Transport Order and its requests keeps them in transport history and also releases their quantity for a new request.

For an unposted source document, the quantity must still be outstanding in Business Central. Plan a quantity already shipped or received in Business Central from the corresponding supported posted document instead.

Posted sales shipments and their sales invoices share the quantity available for an active transport plan. The same applies to posted purchase receipts and their purchase invoices. For example, if a shipment of 100 units already has active requests for 60, its invoice can add at most the remaining 40. Creating the invoice request first also reduces the shipment's available quantity. Each invoice line remains limited by its own quantity; partial and combined invoices use their recorded links to the relevant shipments or receipts. A standalone invoice without a related shipment or receipt keeps its own limit. Transport planning does not check stock availability.

Deleting a request or posting it with its Transport Order releases its allocation for both related documents. Existing requests retain their source links; planning from an invoice does not move a shipment request to the invoice. Use **Transport Requests** or **Transport Orders** on the related document to view active plans that occupy its quantity. Previously created overlapping plans are not removed automatically: reduce or delete the excess before adding more.

Requests created from posted documents preserve the source unit conversion and recorded base quantity. A later change to the item's unit conversion or quantity rounding does not reinterpret the posted cargo. Partial allocations share the recorded base quantity, and the final allocation receives its exact remaining base quantity. The request also takes the source line's recorded gross weight, net weight, and volume. Moving cargo to a new request preserves these values and any adjustments already made on the request.

Posting a Transport Order records the trip and its costs; it does not prove that the planned goods were delivered. If goods were missed, not delivered, or returned, use **Transport Request Planning** to select those items and enter the quantity needed for the next trip. Repeat this after each posted trip as often as needed. Shipper TMS keeps every trip in history; it does not automatically identify missed items or select them for another request.

**Repeat Delivery** on a Transport Request line shows whether a posted request exists for that exact source document line. This flag is informational: it does not confirm the outcome of the previous trip or limit the next plan.

Automatic creation on release is enabled separately for sales and purchase orders, invoices, credit memos, and return orders in [TMS Setup](setup.md#automatic-transport-requests-by-document-type). It also requires **Transport Request Policy = Automatic Allowed** on the document. When enabled for that type, releasing the source document again can create requests for all currently free outstanding quantities, including quantities from trips already posted in TMS. Use manual planning when only selected items should be planned again. Disabling automatic creation leaves reconciliation of existing requests active.

## Automatic processing without a Shipper TMS license

**A user does not need a Shipper TMS license to work with a Sales, Purchase, or Transfer document just because it is linked to a Transport Request (TR) or Transport Order (TO).** The user can continue normal Business Central operations on that source document with the appropriate Business Central license and permissions. Shipper TMS maintains the transport links automatically.

| Source document | Operations available without a Shipper TMS license |
|---|---|
| Purchase documents | Release, Receive, Invoice, and Receive and Invoice |
| Sales documents | Release, Ship, Invoice, and Ship and Invoice |
| Transfer Orders | Release, Ship, Receive, and both Direct Transfer posting modes |
| Existing source documents | Reopen and edit permitted fields, delete or recreate source lines, supported shipment/receipt Undo, and Sales document restoration from archive |

This does not bypass normal business checks. For example, changing cargo already assigned to an **In Progress** Transport Order can still be blocked. A transport-access notification is informational: the missing TMS license itself is not a reason to stop an otherwise permitted source-document operation.

Release creates Transport Requests when the document-type switch and document policy allow it, and reconciles existing requests even when automatic creation is off. Posting updates the transport source links and preserves the remaining allocation during partial shipment or receipt. This also applies to **Ship and Invoice** on a Sales Order: the existing request retains its link to the posted shipment.

For a **Transfer Order**, both **Ship** and **Receive** use this automatic access. Shipment moves the allocated part to the posted Transfer Shipment and leaves any unshipped remainder on the order. Receipt keeps the request linked to that shipment; it does not create another transport demand or move the request to the receipt. The request remains available to TMS users after the last receipt deletes the completed Transfer Order. Partial shipments and receipts follow the same rule.

For **Direct Transfer**, the **Receipt and Shipment** posting mode retains the shipment as the source. The **Direct Transfer** posting mode instead retains the posted Direct Transfer line.

Service access also covers transport maintenance when native source lines are deleted or recreated, when a Sales document is restored from archive, and when a shipment or receipt is undone. This includes deleting source lines after a fully invoiced order is completed and maintaining related transport charge assignments.

These automatic operations do not grant access to the Transport Request card, planning pages, or manual TMS commands. Those functions still require the appropriate Shipper TMS license and permissions. Normal document, quantity, address, packing, and transport-status checks continue to apply; a failed transport update must be resolved before completing the source operation. Optional Logistic Units processing remains subject to that app's access requirements. Administrative conversion of global logistic-unit base units is a separate operation and is not covered by this source-document access.

## Notification about linked transport documents

On integrated source document cards, Shipper TMS checks the current document for active Transport Requests and Transport Orders. If you cannot open the linked transport document, a notification explains the link and the reason.

Source document list pages do not show this notification. This applies to sales and purchase orders, invoices, credit memos, return orders, and posted document lists. Open the document card to see its transport notification.

| Situation | Notification |
|---|---|
| No active TR or TO is linked | No transport-access notification |
| A TR or TO is linked, but you have no Shipper TMS license | The message identifies the link and asks you to contact your administrator about the license |
| You have a Shipper TMS license, but your permission sets do not allow access | The message identifies the link and explains that permissions are missing |
| You have the license and access to the linked transport document | No transport-access notification |

A Transport Request means that transportation has been requested for the document. A linked Transport Order takes priority and the message explains that transportation is being planned. It includes the request numbers (**TR**) and transport order numbers (**TO**) so you can quote them to your transport planner.

Assigned vehicle numbers are shown only when the Transport Order has an existing vehicle selected in **Vehicle No.** If no vehicle is assigned, the message says so; if only some orders have a vehicle, it identifies that planning is still incomplete. A Transport Order alone does not prove that a truck has been scheduled, and the notice does not imply that all goods on a partly allocated document are planned.

Numbers are unique and sorted. Each list shows up to five complete numbers, followed by the number of additional references when needed. Only active TMS documents are considered. Posted TMS history alone does not trigger the notification, but an active request or order linked through a posted Business Central shipment or receipt can still be found. The message separately explains whether access is missing because of the license or permission sets.

The notification is refreshed with the current document card. It is removed when the link is no longer present, access becomes available, or the card closes. Repeated refreshes do not duplicate an unchanged message. This is information for the user and does not prevent normal release or posting. If your native document permissions prevent reading related posted records, the notification uses the exact source links it can resolve. Search for [Shipper TMS License](setup.md#check-your-license-and-permissions) to review your access and download a summary for your administrator.

## Invoice a posted sales shipment before posting transport

You can create the Transport Order, post the sales shipment, invoice that shipment, and then post the Transport Order after recording the required delivery evidence.

When warehouse shipment handling is required, post the **Warehouse Shipment** first. Create a **Sales Invoice**, use **Get Shipment Lines** to select the resulting posted sales shipment, then **Release** and **Post** the invoice. Releasing the invoice must not create another transport allocation for those shipped items.

Sales Invoice lines created with **Get Shipment Lines** do not create another Transport Request when the invoice is released or posted, including automatic posting by a job. The existing request keeps its posted Sales Shipment source, quantities, and Transport Order assignment. **Sales Invoice Auto TR** still applies to standalone item lines on the same invoice.

Shipment-backed lines on an unposted invoice are also excluded from new manual transport planning. Plan any additional trip from the posted shipment or, after invoicing, from the posted invoice within their shared available quantity.

When posting an existing shipment-backed invoice line, Shipper TMS removes any Transport Request lines still linked directly to that unposted invoice line. This also cleans up requests created under the previous behavior. The cleanup uses the exact invoice line reference; it does not remove the original shipment request or its delivery evidence. An empty request is deleted, while a request containing other source lines is retained and recalculated.

Normal source-deletion rules apply. Empty requests can be removed from Open or Released Transport Orders with their route lines and charge assignments. If a request being removed belongs to an **In Progress** Transport Order, invoice posting is blocked until that obsolete invoice request can be resolved under the normal status rules. This restriction concerns the invoice-linked request being removed; the original shipment's Transport Order can remain In Progress. Cleanup is part of invoice posting and rolls back if posting fails. It is not a bulk cleanup of previously posted invoices or transport history.

## Posting standalone invoices and credit memos

Posting a standalone **Sales Invoice**, **Sales Credit Memo**, **Purchase Invoice**, or **Purchase Credit Memo** preserves the item quantities already planned in active Transport Requests. The requests keep their numbers, cargo quantities, units, and Transport Order assignments. The source link changes to the resulting posted document.

| Source document | Posted source when the intermediate document is created | Posted source when that option is off |
|---|---|---|
| Sales Invoice | Sales Shipment | Sales Invoice |
| Sales Credit Memo | Return Receipt | Sales Credit Memo |
| Purchase Invoice | Purchase Receipt | Purchase Invoice |
| Purchase Credit Memo | Return Shipment | Purchase Credit Memo |

The corresponding Business Central options are **Shipment on Invoice**, **Return Receipt on Credit Memo**, **Receipt on Invoice**, and **Return Shipment on Credit Memo**. The purchase options are on **Purchases & Payables Setup**. When the intermediate document exists, the request keeps that source; the financial document does not create a second cargo allocation.

For example, if 60 of 100 units on a standalone Sales Invoice are assigned to a Transport Order, posting with **Shipment on Invoice** off keeps those same 60 units on the same request and order, linked to the posted invoice. Posting does not add the remaining 40 units to the plan. The same source-link transfer is allowed for an **In Progress** Transport Order because the planned cargo and assignment stay the same. Normal accounting, quantity, and packing checks still apply.

This applies to subsequent postings. It does not automatically restore requests or route assignments removed by earlier postings, and it does not rewrite posted transport history.

## Change and release a source document again

Sales, Purchase and Transfer Orders follow the same sequence: reopen the document, edit it, and choose **Release** again. Existing active Transport Requests are reconciled before optional automatic creation. This also applies when the document's automatic-creation switch is off.

- Decreasing the total quantity removes excess active allocation. Increasing it adds the change to an eligible existing allocation. Synchronization alone does not fill a deliberately partial manual plan or duplicate its lines. When automatic creation is enabled, its subsequent creation step can plan the remaining free quantity as described above.
- Already shipped or received quantities are excluded from the remaining plan. For a Transfer Order, changing **Qty. to Ship** alone is a partial shipment; reducing **Quantity** changes the total requirement.
- Deleted transfer lines are removed from the active plan immediately, including deletion of the last line. Zero-quantity lines are removed during reconciliation; Business Central can reject release of an entirely empty or zero-quantity document. Posted transport history and request lines already linked to posted source documents retain their quantities and source links.
- With automatic creation enabled, new eligible source lines are added to a compatible existing request where possible; remaining groups can create new requests. With automatic creation disabled, use **Create Transport Request** or **Transport Request Planning** to include new source lines.
- Requests assigned to an **Open** or **Released** Transport Order can be updated. Changes that require modifying an **In Progress** trip are blocked. Packing and shared-request restrictions still apply.

Transfer load and unload addresses come from the **Transfer-from** and **Transfer-to** fields saved on the document, including manual address edits. The warehouse codes still identify the physical source and destination. A text-only address edit preserves the selected map for the same warehouse; review that map yourself if the physical place has changed. See [changing a source address](transportrequest.md#change-a-source-address-after-planning) for shared-request restrictions.

## Posting with logistic units

When you post a sales or purchase document, Shipper TMS checks that the final logistic-unit packing agrees with the transport plan before posting completes. Conflicting packing still prevents posting.

Posting and packing changes share a planning lock. An operation can wait while another transaction holds that lock. If Business Central reports a lock timeout or deadlock, let the competing operation finish and retry. Other errors require resolving the cause shown by Business Central.

## Undo a shipment or receipt

When you use Business Central **Undo** on a posted sales shipment, purchase receipt, sales return receipt, or purchase return shipment, Shipper TMS reconnects affected active Transport Requests to the original unposted order or return order. Their planned quantities and cargo are retained, and linked logistic units follow the restored source. The corrected posted lines cannot be used for new transport planning.

Requests assigned to an **Open** or **Released** Transport Order keep their assignment. An **In Progress** order blocks Undo. Other conflicts can also prevent the entire operation; see [Undo after transport planning](transportrequest.md#undo-after-transport-planning).

Posted Transport Requests and Transport Orders keep their history. Undo operations completed before this support was introduced are not repaired automatically.

## Source documents after posting

For sales, purchase, and transfer orders, the **Source Documents** summary on a Transport Request and its Transport Order keeps the original order number after shipment or receipt posting. Several partial shipments or receipts of one order share one displayed order number. An invoice used as the request's source keeps its invoice number; a posted source without an original order reference also keeps its own number.

Selecting **Source Documents** offers the available document groups:

| Source order | Group labels when one document is available |
|---|---|
| Sales | **Sales Order**, **Posted Sales Shipment**, **Posted Sales Invoice** |
| Purchase | **Purchase Order**, **Posted Purchase Receipt**, **Posted Purchase Invoice** |
| Transfer | **Transfer Order**, **Posted Transfer Shipment**, **Posted Transfer Receipt**, **Posted Direct Transfer** |

Only groups containing documents are offered. A group with one document has a singular label without a count. Several documents use a plural label and count, such as **Posted Sales Invoices (2)** or **Posted Transfer Shipments (2)**. The count is the number of distinct documents, not their lines. Other source types are available through **Other Source Document** or **Other Source Documents (n)**.

If just one group is available, it opens directly. Within the chosen group, one document opens as a card and several documents open in the corresponding standard list.

The groups cover the original orders represented by the current Transport Request or selected requests. They include all related posted shipments, receipts, invoices, and direct transfers for those orders, including partial postings and posted prepayment invoices. You can open the existing order and its posted documents without waiting for the order to be completed and deleted.

An invoice covering several orders appears once when it includes one of the represented orders. This does not add the invoice's other orders or their documents to the selection. Requests created from an invoice retain their invoice source and are not expanded into every order on that invoice.

For example, after a Sales Order is shipped in two parts, **Source Documents** can still display the Sales Order number on the live request. Select it and choose **Posted Sales Shipments (2)** to inspect the individual shipments. The update refreshes the summaries on existing live requests and their route lines when the original order number can be recovered from the retained source documents.

## Posting a transfer order

When you post a transfer shipment, Shipper TMS moves the corresponding active Transport Request quantities to the **Posted Transfer Shipment**. A partial shipment keeps separate request lines for the shipped quantity and the unshipped balance. For example, shipping 40 of 100 units leaves 40 linked to the posted shipment and 60 linked to the Transfer Order. Request units, recorded base quantities, cargo adjustments, and transport-order assignments are preserved.

If the total order quantity is changed after requests were created, reopen and release the order again before posting. For example, changing **Quantity** from 100 to 40 reconciles the plan to 40; shipping all 40 must not create a request for the discarded 60. If an integration changes an already released order without this step and leaves excessive active allocation, posting stops with a message asking you to reopen and release the order. Posting does not silently rewrite the transport plan.

Transportation status updates are completed at the native posting boundary so that changing the request's source does not invalidate the Transfer Header being saved by Business Central. This applies to full and partial shipments and to a shipment followed immediately by receipt.

The shipment remains the request's source after receipt, including when Business Central deletes the fully completed Transfer Order. Open **Source No.** on the request line to view that shipment. While the original order still exists, its related transport requests and transportation status include both the unshipped balance and the posted shipment portions.

For direct transfers, the posting method determines the source: **Receipt and Shipment** retains the posted shipment; **Direct Transfer** uses the **Posted Direct Transfer**. Receipt does not move the same request to a second source.

Business Central **Undo Shipment**, where permitted before receipt, reconnects active request lines to the original Transfer Order and preserves their quantities and assignments. An **In Progress** Transport Order blocks Undo. Undo is also blocked when an affected active request still has posted outbound logistic-unit packing links: their packing and location must be resolved before reversing the transfer. Corrected shipment lines cannot supply new transport allocations.

For example, a request for 100 units that was split into 40 shipped and 60 outstanding keeps those same two request lines after Undo. Both lines then refer to the original Transfer Order line; their combined quantity is still 100. Undo does not create another request, duplicate the restored quantity or automatically merge the two parts. The existing Transport Order assignment is retained when its status permits the change.

When only selected shipment lines are undone, only their active request contributions return to the order. Other shipment lines retain their sources. Several active requests for the same undone source keep their separate allocations, while posted TMS request history retains its original snapshot. Releasing and shipping the restored order again must move the restored allocation to the new shipment, leaving no active links to the cancelled shipment.

Posted TMS requests keep their historical source snapshot. This change handles subsequent postings; it does not automatically repair source links left by earlier completed transfers. It does not add Transfer sources to standard item-charge assignment.

## Correct or cancel a posted sales invoice

When you use **Correct** or **Cancel** on a posted sales invoice, Shipper TMS sets **Transport Request Policy** to **Not Allowed** on the credit memo that Business Central creates and posts automatically. This accounting reversal does not create a return transport request. A Map Location copied from the invoice's delivery address therefore does not prevent this credit memo from posting when it has no transport requests of its own.

The credit memo's transportation status and displayed transport documents are recalculated from its own links. The policy is saved on the credit memo and copied to the posted credit memo. If another posting error leaves the credit memo open, the saved policy applies when you retry posting it.

The replacement invoice created by **Correct** retains the transport policy copied from the original invoice. Ordinary sales returns, manually entered credit memos, and **Create Corrective Credit Memo** keep their existing transport rules, including the pickup address and Map Location checks described below. Use those flows when goods must physically be collected.

This handling applies to credit memos newly created through **Correct** or **Cancel** after the update. It does not update earlier unposted credit memos automatically. The policy remains an editable document setting; changing the customer or shipment method can apply a new default policy.

## Sales return pickup

Sales Return Orders and Sales Credit Memos use the **Sell-to address on the document** as the pickup point. Change those document fields when the goods must be collected elsewhere. The warehouse destination remains the **Location Code of each line**, or the company endpoint when the location is blank. The standard return **Ship-to** address is not the customer pickup address.

On a Sales Return Order, choose **Transportation > Planning > Time Slot** to select a pickup planning slot from the document's time slot profile. The field is enabled when the document has a profile and disabled when the profile is blank. The profile and initial slot come from the customer's defaults.

Releasing the source again reconciles its existing active requests, including quantity and address changes, even if automatic creation of new requests is disabled. A shared request or an In Progress Transport Order can block the change. See [changing a source address after planning](transportrequest.md#change-a-source-address-after-planning) for the handling of earlier return requests and manually adjusted pickup addresses.

## Location code and company endpoint

Source document lines can create Transport Requests even when **Location Code** is blank.

For sales and purchase returns, the line Location Code supplies the warehouse-side endpoint. A normal purchase uses line locations only in company-address mode with no customer or location selected on the header. An explicit customer, header location or custom delivery address overrides accounting locations for transportation. See [purchase delivery rules](transportrequest.md#purchase-delivery-rules).

Where line-location routing applies, a blank Location Code uses the company endpoint. In company-address purchase mode, its address is the document's saved company Ship-to address.

This supports companies that do not use Business Central locations on document lines. The company Map Location is used for transportation planning only. It does not create warehouse shipment or receipt documents for blank-location lines.

## Drop shipment source documents

For **Drop Shipment** Sales Order lines, create the Transport Request from the **Sales Order**.

Shipper TMS creates the route from the linked Purchase Order vendor or order address to the Sales Order customer or ship-to address. The Sales Line **Location Code** is ignored for this route.

The drop shipment Sales Line must be linked to a Purchase Order line before request creation. If the link does not exist, create or link the Purchase Order first.

Purchase Order lines marked **Drop Shipment** are skipped during Transport Request creation. The Sales Order owns the transport demand so the same vendor-to-customer movement is not created twice.

A selected Customer on the purchase header does not by itself mark the lines as Drop Shipment. A purchase with ordinary lines can therefore use a customer delivery address. Actual linked dropship demand remains owned by Sales, including when purchase sources are selected through manual planning. Posted purchase sources linked directly to a dropship receipt are excluded from duplicate purchase-side planning.

## Split source lines across requests

Use this path when only part of the document should be planned now or when one document must become several transport requests.

1. Open the source document.
2. Choose **Transport Request Planning**.
3. In **Source Lines**, use **Planned Date** to find lines due together. On a Sales Order it shows the line's **Shipment Date**. On a Purchase Order it shows the line's **Expected Receipt Date**.
4. Enter **Qty. to Add** for the quantities you want to plan.
5. Choose **New Transport Request** or **Add to Existing Transport Request**.
6. Release the requests when they are ready for planning.

Use this worksheet when you need to split source document quantities across one or more Transport Requests.

For the full workflow, see [Transport Request Planning](transport-request-planning.md).

## Create Transport Order from a source document

Use **Create Transport Order** after the source document has eligible **Released** Transport Requests, or when **Create Transport Requests Before Transport Orders** is turned on and the source document still has transportable quantities.

If **Create Transport Requests Before Transport Orders** is turned on in [TMS Setup](setup.md), Shipper TMS can create missing Transport Requests first, creates them in **Released** status, releases existing **Open** Transport Requests, and then creates one Transport Order. If the setting is turned off, this is a manual request-first flow: only existing **Released** Transport Requests are used, and **Open** requests must be released by the user before a Transport Order can be created.

1. Open the source document.
2. Choose **Transport Requests** and confirm that at least one linked request is **Released**.
3. Return to the source document.
4. Choose **Create Transport Order**.
5. Confirm the prompts shown by the system.
6. Open **Transport Orders** from the same source document to review the created orders.

Expected result:

- Shipper TMS creates one Transport Order for all eligible released requests that are not already assigned.
- When the setup option is on, missing eligible requests are created in **Released** status and existing **Open** requests are released before the Transport Order is created.
- Requests that are already **Assigned** are skipped. When the setup option is off, requests that are still **Open** are skipped too.
- All eligible requests are included in the same Transport Order; this action does not split or filter them by route, transportation conditions, or vehicle capabilities.
- Create a Transport Order manually when route, transportation conditions, or vehicle capabilities must drive which Transport Requests are selected.
- The created Transport Order can be opened for carrier, vehicle, driver, route, and warehouse planning.

## When to use each action

| User goal | Use this action |
|---|---|
| Create transport demand for all remaining eligible quantities | **Create Transport Request** |
| Split quantities, dates, routes, or transport conditions before planning | **Transport Request Planning** |
| Open demand already created for this document | **Transport Requests** |
| Create one Transport Order from all released unassigned requests | **Create Transport Order** |
| Open active trips linked to this document | **Transport Orders** |
| Recalculate the source document's transport progress | **Update Transportation Status** |

## Transportation Status values

| Status | Meaning |
|---|---|
| *(blank)* | No transport activity exists yet |
| **Partial Transport Request** | Some quantity is assigned to Transport Requests |
| **Transport Request** | All relevant quantity is assigned to Transport Requests |
| **Partial Transport** | Some quantity is already assigned to a Transport Order |
| **Transport** | All relevant quantity is assigned to Transport Orders |
| **Delivered** | Posted transport history exists and no active plan remains. It does not confirm physical delivery or prevent another request |

## Good to know

- Manual request creation from unposted source documents requires the source document to be **Released**.
- **Create Transport Request** is for remaining eligible quantities.
- **Transport Request Planning** is for partial quantities and controlled distribution.
- When the company address is the pickup or delivery point for a line with a blank **Location Code**, check its company Map Location. For purchases with a customer, header location or custom delivery address, check the destination on the purchase document. [Purchase delivery rules](transportrequest.md#purchase-delivery-rules)
- Drop shipment demand is created from the Sales Order. The related Purchase Order drop shipment lines are skipped.
- Posted documents are useful when transport planning starts after posting.
- Posted Transport Orders and requests remain in history and do not block repeat planning. Review the needed lines and quantities before creating another request.
- **Transport Requests** opens only linked unposted requests and is unavailable when none exist. Requests in **Open**, **Released**, or **Assigned** status enable the action; posted history alone does not.
- **Transport Orders** opens linked active orders. Once there is no active order, select **Transportation Documents** to open linked posted Transport Orders. If both active and posted orders exist, open **Posted Transport Orders** to find the earlier trips.
- Customer, vendor, location, company, ship-to, and order-address map data improve automatic route creation.

## Troubleshooting

| Problem | What to check |
|---|---|
| **Create Transport Request** is unavailable on a document card | Check your TMS license and permissions. Release an unposted source. On sales and purchase documents, check that **Transport Request Policy** allows manual creation. |
| No Transport Request was created | Check for item lines with remaining quantity and valid pickup and delivery points. If the company address is used, check the company Map Location. |
| Drop shipment request is not created | Create or link the Purchase Order from the Sales Order drop shipment line first. |
| **Create Transport Order** is unavailable | If **Create Transport Requests Before Transport Orders** is off, at least one linked Transport Request must be **Released** and not already assigned to a Transport Order. If the setting is on, check that the source document still has eligible transportable quantities or an existing **Open** or **Released** unassigned Transport Request. |
| Only some quantities were planned | Open **Transport Request Planning** and review already distributed quantities. |
| The route or zone looks wrong | Compare the request with the saved planning fields on the source document. Review these fields before creating the next request. |
| The pickup or delivery address looks wrong | Check the document addresses, line locations and assigned map locations. On a Purchase Order, also check the **Ship-to** selection. |

## Related

- [Transport Request](transportrequest.md)
- [Transport Request Planning](transport-request-planning.md)
- [Transport Order](transportorder.md)
- [Map Locations](maplocation.md)
