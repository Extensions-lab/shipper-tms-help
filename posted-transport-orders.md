---
title: "Posted Transport Orders"
description: "Review posted Transport Orders, posted lines, route stops, charges, and execution history after a trip is posted."
---

# Posted Transport Orders

A **Posted Transport Order** is the read-only history of a completed Transport Order.

Use it to review what was posted:

- route stops,
- vehicle, driver, and carrier,
- source document links,
- capacity totals,
- transport charges,
- charge assignments,
- execution entries and their attachments.

![Posted Transport Order](resources/posted-transport-orders/screenshot-posted-transport-order.png)

## How records are created

Posted Transport Orders are created when a Transport Order is posted.

Posting removes the live order and stores the result in posted history.

## What moves to history

| Live record | Posted or history record | What it preserves |
|---|---|---|
| Transport Order header | Posted Transport Order header | Final carrier, driver, vehicle, dates, totals, route context, and document numbers |
| Transport Order Lines | Posted Transport Order Lines | Final load, unload, route-stop, and source document references |
| Transport Charges | Posted Transport Charges | Final charge amounts and source links |
| Charge Assignments | Posted Charge Assignments | Final allocation basis and assigned amounts |
| Execution Entries | Execution Entries linked to posted history | Status events, PoD facts, and attachments created before posting |

## Related record types

| Record type | Meaning |
|---|---|
| **Transport Order Lines** | Live route stops and request lines on an unposted Transport Order |
| **Posted Transport Order Lines** | Read-only route and source-line history after posting |
| **Execution Entries** | Delivery events, statuses, coordinates, proof notes, or integration facts |
| **Execution Entry Attachments** | Pictures, signatures, documents, or other evidence attached to an execution entry |

## Open a posted order

If you know the trip number, search for **Posted Transport Orders** and open the matching order.

If you know the source document, for example a Posted Sales Shipment, select its **Transportation Documents** value. When there are linked posted orders and no linked active order, a single posted order opens directly. With several posted orders, select the trip from the filtered list. If a later trip is still active, the field opens the active order or orders first. Use **Posted Transport Orders** to look up the earlier trip directly.

## What you can do

| On the posted order | Use it for |
|---|---|
| **Show Route** | Review the posted route on the map |
| **Execution Entries** | Review delivery and proof-of-delivery facts |
| **Charges** | Review posted charge lines, assigned amounts, and the related financial source |

![Posted Transport Order history](resources/posted-transport-orders/screenshot-posted-transport-order-history.png)

## Review financial allocation

In **Charges**, use **Allocated and Posted** to review the amount of the linked item charge that has been financially posted in Business Central. The amount excludes VAT and uses the charge's **Currency Code**; a blank currency code means LCY.

This value is calculated when you view the history. It can change when an invoice is posted after the Transport Order. A later cancellation or explicitly related credit memo changes the status to **Review corrections** and hides the amount. The saved **Amount**, **Amount (LCY)**, and **Assigned Amount** remain the original Transport Order history.

1. Open the posted order and locate the charge.
2. Read **Allocated and Posted** together with its status and **Currency Code**.
3. Select the amount to open the related **Value Entries** and inspect the item-charge allocations that support it.

| Status | Meaning |
|---|---|
| **Posted** | Linked financial posting was found, with item-charge allocation evidence for nonzero amounts. A zero-value posted charge can have no Value Entries. The amount may cover only part of the charge; this status does not confirm full invoicing or payment. |
| **Not yet posted** | The source is known and no financial posting has been found. The amount is zero. |
| **Unavailable** | The amount cannot be established, for example because source records or history are missing, access is restricted, or the financial document currency differs from the saved charge currency. This does not mean that nothing was posted. |
| **Review corrections** | A cancellation or explicitly related credit memo was found. The amount is hidden; inspect the related financial documents to establish the corrected charge amount. |

For example, a saved charge is **300 EUR**. Before financial posting, its status is **Not yet posted** and the amount is **0**. After a partial invoice of **120 EUR**, it shows **120 EUR** with status **Posted**. Once the remaining **180 EUR** is invoiced, it shows **300 EUR**. If an explicitly related credit memo of **50 EUR** is then posted, the status becomes **Review corrections** and the amount is hidden. Open the financial documents to review the correction; the field does not automatically calculate a net invoice-and-credit balance.

If the charge's source is itself a credit memo, its amount is shown with the opposite sign to the credit memo line. For example, a source credit memo line of **50 EUR** shows **-50 EUR**. Invoice amounts retain their original sign, including negative charge lines. Value Entries provide the allocation evidence, while the displayed amount comes from the related posted document lines in document currency. Their ledger amounts can use LCY and different signs, so they need not sum to the displayed figure directly. A valid zero-value posting can show **Posted** with no Value Entries to open.

For a charge linked through a receipt or shipment, the calculation follows the original order's charge line and includes its partial financial postings. It covers that whole charge line, rather than only one receipt or shipment. The invoiced quantity in the receipt/shipment history must match the quantity in the linked financial lines. A mismatch, such as a deleted partial invoice, makes the amount **Unavailable**. The same check applies to return shipments/receipts and their credit memo lines.

Posting a standalone Sales Invoice or Sales Credit Memo now preserves the charge's exact posted financial source, including when posting also creates a shipment or return receipt. Existing charge amounts in posted Transport Order history are preserved. Older standalone documents whose charge history retained only a shipment link can show **Unavailable** when the financial line cannot be identified reliably.

Correction detection uses cancelled-document records and the posted credit memo's **Applies-to Doc. No.** link to the invoice. It does not trace later applications through customer or vendor ledger entries, or unrelated standalone credit memos. The field is not a net receivables/payables or payment balance.

## Good to know

- Posted orders are read-only operational history.
- Use the posted order for audit and customer-service questions.
- Financial corrections should be handled through the related sales, purchase, or finance documents.
- For a signed delivery note or photo, open **Execution Entries**, then select the attachment count on the delivery event.

## Delete a posted order

With permission to delete, open the posted order card and use the standard **Delete** action.
Deletion removes that order's header, route lines, transport charges, charge assignments, and vehicle configuration together.
If deletion fails, the order and its related data are retained.

Other orders, Posted Transport Requests, transportation entries, and execution entries with their attachments remain in history.
Deleting a posted order does not reverse financial posting in Business Central.

## What is no longer editable

After posting, users should treat the posted order as history. Do not expect to change:

- carrier, vehicle, or driver assignment;
- route stops or stop sequence;
- Transport Request assignment;
- posted transport charge lines and allocation history;
- source document links copied to posted history.

If a business correction is needed, handle it through the related finance, warehouse, or source-document correction process instead of editing posted transport history.

## Troubleshooting

| Problem | What to check |
|---|---|
| The posted order is missing | Confirm the live Transport Order was posted. Released or In Progress orders are still live documents. |
| A user cannot edit the posted order | Posted Transport Orders are read-only by design. |
| Execution entries are missing | Check whether the delivery integration recorded an event for the order line before posting. To investigate provider activity, review **Telematics Routes**, **Telematics Trips**, or **Telematics Events**. |
| Charges do not match finance expectations | Review posted charges and the related sales or purchase documents used for billing or self-billing. |

## Related

- [Transport Order](transportorder.md)
- [Execution Entries](execution-entries.md)
- [Transport Charges](transport-charges.md)
- [Reports and Documents](reports.md)
