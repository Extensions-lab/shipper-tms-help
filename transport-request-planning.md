---
title: "Transport Request Planning"
description: "Distribute source document lines across one or more Transport Requests."
---

# Transport Request Planning

Use **Transport Request Planning** when one source document must be split across one or more Transport Requests.

Use it when you need to:

- create requests for only part of a document,
- split one order into several deliveries,
- add remaining quantities to an existing Open request,
- move quantities between Open requests,
- release or reopen all related requests from one page.

![Transport Request Planning](resources/transport-request-planning/screenshot-transport-request-planning-worksheet.png)

## Before you start

- The source document must be released when it is an unposted sales, purchase, or transfer document.
- Source lines must still have remaining quantity that can be assigned to transport.
- Use this worksheet before creating a Transport Order if one source document must become several requests.
- Existing requests must be **Open** before you add or move quantities to them.

## How the page is organized

| Area | Purpose |
|---|---|
| **Source Lines** | Shows **Planned Date**, source quantities, posted quantities, distributed quantities, remaining quantities, and **Qty. to Add** |
| **Planned Transport Requests** | Shows the Transport Requests and request lines already created for this source document |
| **Transport Request Summary** | Shows totals for the selected request |

**Transport Request Summary** shows weight, volume, and footage according to the capacity controls enabled in **TMS Setup**. Footage is also shown when it is the only enabled dimension. After changing these controls, close and reopen the planning worksheet to apply the new selection.

### Plan by source date

**Planned Date** in **Source Lines** shows when the goods are scheduled to ship or be received. Most sources supply a date for each line, so one order can show several dates.

| Source | Planned Date |
|---|---|
| Sales documents, including posted documents and returns | **Shipment Date** from the line |
| Purchase documents, including posted receipts, invoices, and credit memos | **Expected Receipt Date** from the line |
| Transfer Orders and posted transfer shipments | **Shipment Date** from the line |
| Posted transfer receipts | **Receipt Date** from the line |
| Posted purchase return shipments | **Expected Receipt Date** from the document header, because these posted lines do not store that date |

Use the **Planned Date** column heading to sort the source lines or filter by a date or date range. The field is read-only. Change the date in the source document when applicable, then choose **Refresh** to reload it. If the source date is blank, **Planned Date** is also blank. This date does not change the load or unload dates on a Transport Request.

Filtering controls which rows are displayed. **Fill Quantity** and **Clear Quantity** still apply to all source lines, and request creation includes every line with **Qty. to Add** greater than zero, including hidden rows. To plan only one date, clear the quantities before filtering and enter **Qty. to Add** on the required rows. **Refresh** resets the source-line filters and sorting.

## Create a new request from selected quantities

1. Open the source document.
2. Choose **Transport Request Planning**.
3. In **Source Lines**, enter **Qty. to Add** on the lines you want to plan.
4. Choose **New Transport Request**.
5. Review the created request number or request count.
6. Release the request when it is ready for planning.

Expected result:

- Shipper TMS creates one or more Transport Requests for the selected quantities. Each new request takes its zone, route, and route sequence from the source document, including when you split the remaining quantity after an earlier request was created.
- Source line balances update so users can see distributed and remaining quantities.
- Released requests become available in Transport Order planning.

![Transport Request Planning split lines](resources/transport-request-planning/screenshot-transport-request-planning-split-lines.png)

## Example: split one order into two deliveries

A Sales Order has 100 units. The customer wants 60 units delivered Monday and 40 units delivered Thursday.

1. Open the Sales Order and choose **Transport Request Planning**.
2. Enter `60` in **Qty. to Add**.
3. Choose **New Transport Request**.
4. Open the created request and set the Monday load and unload dates.
5. Return to **Transport Request Planning**.
6. Enter `40` in **Qty. to Add**.
7. Choose **New Transport Request** again.
8. Set the Thursday dates on the second request.

Expected result:

- the source line shows the full quantity as distributed;
- the document has two linked Transport Requests;
- each request can be released and planned into a different Transport Order.

## Already assigned quantities

The worksheet shows what has already been distributed from each source line. Use these quantities before entering a new **Qty. to Add** value.

| Quantity | Meaning |
|---|---|
| **Source Qty.** | Quantity on the source document line, in its item unit |
| **Posted Qty.** | Quantity already shipped or received against the unposted source line in Business Central |
| **Distributed Qty.** | Quantity reserved by active requests, including those against a related posted shipment or receipt and its invoice |
| **Remaining Qty.** | Quantity available for a new or existing request |
| **Overallocated Qty.** | Amount by which the active plan exceeds the source quantity still available after shipment or receipt |
| **Qty. to Add** | Quantity you want to add in the current action |

When **Remaining Qty.** is zero, review the active requests before adding cargo. Reducing or deleting an allocation frees that quantity. Posting a Transport Order also frees its allocation for another trip. If Business Central has already shipped or received the goods, open the supported posted source to plan the next trip. See [Available quantities and repeat planning](source-documents.md#available-quantities-and-repeat-planning).

## Add quantities to an existing request

Use this when an Open Transport Request already exists for the same source document.

1. Enter **Qty. to Add** on the source lines.
2. Choose **Add to Existing Transport Request**.
3. Select the Open Transport Request.
4. Confirm the added lines in **Planned Transport Requests**.

## Move quantity to another request

1. In **Planned Transport Requests**, select an item line on an **Open** request and review its **Qty. to Transport**.
2. Choose **Move to Another TR** and select another **Open** request for the same source document. The action moves the entire planned quantity on the selected line.
3. Choose **Refresh** and verify the two requests and their balances.

To send only part of an unpacked line on a different request, first reduce **Qty. to Transport** on the original request to the amount it will carry. In **Source Lines**, enter the released quantity in **Qty. to Add**, then choose **Add to Existing Transport Request** or **New Transport Request**.

## Useful actions

| Action | Use it for |
|---|---|
| **Fill Quantity** | Set **Qty. to Add** to the remaining quantity on all source lines |
| **Clear Quantity** | Set **Qty. to Add** to zero on all source lines |
| **New Transport Request** | Create request(s) from selected source lines |
| **Add to Existing Transport Request** | Add selected quantities to an Open request |
| **Refresh** | Recalculate source and distribution balances |
| **Release All** | Release all Open requests for this source document |
| **Reopen All** | Reopen Released requests that are not assigned to a Transport Order |

## Rules

- **Qty. to Add** cannot be negative.
- **Qty. to Add** cannot exceed **Remaining Qty.**.
- You can move quantities only to Open requests.
- Released requests must be reopened before you change their lines.
- Requests already assigned to a Transport Order cannot be reopened from this worksheet.
- Setting **Qty. to Transport** to zero removes that request line. Removing or moving the last line removes the empty request after the operation succeeds.
- A request must contain a positive **Qty. to Transport** before it can be released.

## Packed goods and logistic unit estimates

Physical logistic units must stay intact during planning. If all 100 units of a source line are already packed, you cannot create a request for only 60 of them. The request must include at least the packed quantity. A source line linked to physical logistic units cannot be shared between several active requests, because those requests would refer to the same physical units.

When a physical logistic unit contains several lines of the same source document, include those lines together in the same request. This also applies to nested packing: two boxes inside the same pallet belong to one intact packing group. Moving or removing one line must not leave the other contents of that group in a different plan. Separate the relevant contents into independent units before planning different source lines separately. A rejected operation leaves the previous plan unchanged.

The check also works in the other direction when you create or increase packing. If a source line has already been split into requests for 60 and 40, you cannot then pack that line into a physical unit. Both requests would refer to the same units. First bring the source line's transport quantities together in one request, or remove its transport allocations before packing. Simply creating two pallets for the same source line does not allocate one pallet to each request.

If there is only one request for 60 base units, packing up to 60 is allowed; packing 100 is rejected. Increase the quantity in that request first if it must carry the whole 100. Packing without any active transport request remains possible.

Combining existing units under one parent is also checked against their transport plans. Units containing different lines of the same document assigned to different requests must remain independent. Detaching a unit or reducing packing remains available to correct the packing.

When one packing operation changes several links, the check uses the final combined result. For example, moving 20 items between units with quantities 10 and 50 produces 30 and 30; the planned total remains 60. Replacing a nested unit checks the packing after the old unit has been removed and the new one added.

If another session is changing transport planning and the packing check cannot obtain its lock, the operation is cancelled with a message. Retry after the other changes finish. The check is never silently skipped because planning is busy.

When you release a request from its card, the request list, or this worksheet, and when you assign it to a Transport Order, its current packing is checked again. Error messages identify the source document and line, the affected physical unit, conflicting request numbers or planned and packed base quantities, and the action needed to continue.

Estimated logistic units describe expected packing. They do not assign physical pallets to a trip. With **Build Estimated Logistic Units** enabled, successful quantity changes rebuild the estimate from the final request lines. Moving goods updates both requests. For example, selecting 60 unpacked items with a rule of 10 items per pallet produces an estimate of 6 pallets.

With automatic estimation disabled, existing estimates and a manually entered **Estimated Logistic Units** count are preserved. After changing cargo with an existing estimate, the worksheet reminds you to review it. Use **Estimate** on the request to replace the estimate using the current packing rules.

**Refresh** updates the displayed balances and retains a valid **Qty. to Add** selection. It does not redistribute other requests or replace manual estimates.

## Troubleshooting

| Problem | What to check |
|---|---|
| **Qty. to Add** is not editable | Check **Remaining Qty.**, source-line eligibility, and whether the quantity is already assigned to a request with status **Assigned**. |
| No eligible lines are shown | Confirm the source document is supported, released when required, and still has item quantities that are not fully assigned. |
| Lines copied with **Get Shipment Lines** are missing from an unposted Sales Invoice | Those lines bill goods already shipped. For another trip, plan the available quantity from the posted sales shipment or, after posting, the posted sales invoice. Standalone item lines on the same invoice remain eligible. See [invoicing a posted shipment](source-documents.md#invoice-a-posted-sales-shipment-before-posting-transport). |
| Existing request cannot be selected | Only **Open** requests can receive added or moved quantities. |
| **Release All** does not release a request | The request must have required load and unload date/time values and at least one line with positive **Qty. to Transport**. |
| A split or move is rejected for a logistic unit | Keep the packed quantity and all linked lines of the same source document, including nested packing, in one request. For different source lines, separate their physical packing first. |
| Packing is rejected after splitting a source line | Bring that source line's transport quantities together in one request, or remove its transport allocations before packing. Different pallets alone do not allocate one source line between requests. |
| Packing exceeds the quantity in the request | Pack only the planned quantity, or increase that request's quantity first. The error compares both quantities in base units. |
| Combining units under a parent is rejected | Check the request numbers in the error. Keep units with conflicting transport plans independent, or revise the plans before combining the units. |
| Packing reports that the transport-planning lock could not be acquired | Retry after other planning changes finish. If the message gives another cause, such as missing permissions, resolve that cause first. |
| An estimate review message appears | Automatic estimation is disabled. The previous estimate was retained; check it against the new cargo quantity. |
| **Reopen All** skips a request | Requests already assigned to a Transport Order cannot be reopened from the worksheet. |
| Balances do not look current | Choose **Refresh** to recalculate source and distribution quantities. |

## Related

- [Source Documents](source-documents.md)
- [Transport Request](transportrequest.md)
- [Transport Request Load Planning](loadmanagement.md)
- [Truck Load Management](truckloadmanagement.md)
