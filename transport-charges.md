---
title: "Transport Charges"
description: "Use Transport Charges to record carrier cost, rebill customers, and allocate freight cost across Transport Requests and source document lines."
---

# Transport Charges

Use **Transport Charges** on a Transport Order to manage freight cost and re-billing.

Transport charges can support:

- carrier purchase charges,
- sales re-billing charges,
- self-billing purchase invoices or purchase orders,
- sales invoices for transport charges,
- allocation across requests, stops, and source document lines.

![Transport Charges on a Transport Order](resources/transport-charges/screenshot-transport-charges.png)

## Where to work

1. Open a [Transport Order](transportorder.md).
2. Go to the **Charges** section.
3. Add or review charge lines.
4. Use **Show Assignment** when the amount must be distributed.

Expected result:

- The Transport Order shows the carrier cost or customer re-billing amount.
- Assigned amounts explain how the charge is distributed across requests, stops, or source document lines.
- Posting is easier to validate because unassigned or unlinked charges are visible before execution is completed.

## Amounts exclude VAT

Shipper TMS uses amounts **excluding VAT** as the common basis for transport rates, carrier cost comparisons, purchase and sales charges, and charge allocations. Enter manual prices, rates, and fees without VAT. **Price**, **Amount**, **Amount to Assign**, and assigned amounts all use this basis. **Amount (LCY)** is the same amount excluding VAT expressed in the company's local currency; currency conversion does not add VAT.

This common basis makes transport costs comparable across different VAT rates and Business Central localizations, whether source documents display prices including or excluding VAT. Business Central remains responsible for calculating and posting the tax according to the document, tax setup, and localization. TMS amounts represent transport cost or revenue excluding VAT, rather than the invoice total payable including VAT.

For example, an invoice price of 120 including 20% VAT represents a transport cost of 100 in TMS. Compare it with a carrier rate of 100 excluding VAT, and allocate 100 across the Transport Requests. Keep the currency basis consistent as well: excluding VAT does not make amounts in different currencies directly comparable or automatically convert them.

For linked documents, **Add Carrier Invoice Lines** and **Update** read the amount excluding included VAT and account for the applicable discounts and rounding. When creating source document lines, TMS uses the target document's price basis. See the purchase and sales actions below for the supported operations and tax-specific requirements.

## Charge line fields

| Field | Use |
|---|---|
| **Type** | Purchase or Sales charge behavior |
| **Charge No.** | Item charge or charge code used by your finance process |
| **Customer/Vendor Name** | For a sales charge, the Bill-to Customer that pays for transportation; for a purchase charge, the vendor account |
| **Quantity** | Charge quantity |
| **Price** | Unit price excluding VAT |
| **Amount** | Total line amount excluding VAT, after applicable discounts |
| **Currency Code** | Currency of the charge price and amount; a blank code means local currency (LCY) |
| **Amount (LCY)** | Read-only equivalent of the amount excluding VAT in the company's local currency |
| **Assigned Amount** | Amount excluding VAT already allocated inside Shipper TMS |
| **Assigned Amount to Source Line** | On an open Transport Order, amount excluding VAT distributed on the linked source document's current item-charge assignments |

Quantity, Price, Amount, and Currency Code retain their document-currency meaning. **Amount (LCY)** is a separate value and does not replace Amount or change the currency of item-charge assignments.

For manually entered charges, Amount (LCY) uses the exchange rate for the Business Central **work date**. It is recalculated when the amount or currency changes. For charges linked to a purchase or sales document, it uses that document's posting date and currency factor. If the currency code is blank, Amount (LCY) equals Amount.

Use **Update** to synchronize open source document lines and refresh Amount (LCY). This also recalculates manually entered charges at the work-date rate. Existing open charges can be refreshed with this action after upgrading. Amount (LCY) is saved in posted Transport Order history; existing posted history is not automatically revalued. Zero or previously uncalculated LCY amounts display as blank.

For linked purchase and sales charges, Update preserves the amounts allocated to requests when the final quantity, net amount, and currency have not changed. This includes discounted charges. A change to that financial basis clears the TMS allocation so it can be reviewed and applied again; a change to the source price offset by a discount, with the same quantity and net amount, preserves it.

### Financial allocation after posting the Transport Order

In [Posted Transport Orders](posted-transport-orders.md#review-financial-allocation), **Assigned Amount** preserves the allocation inside TMS. **Allocated and Posted** shows the linked charge amount already financially posted and supported by Business Central item-charge Value Entries. This amount excludes VAT and uses the saved charge's **Currency Code**, including a blank code for LCY.

The history calculation follows later invoices without changing the saved charge amounts. Select the amount to inspect the supporting Value Entries. Read its status as well: **Posted** can represent partial invoicing, **Not yet posted** is a known zero, and **Unavailable** or **Review corrections** requires checking the financial source. A zero-value posted charge can have no Value Entries. The status does not indicate whether the invoice has been paid.

For receipt or shipment links, the amount includes the partial financial postings of the original order charge line. If the invoiced quantity in the receipt/shipment history does not match the linked financial lines, the amount is **Unavailable**; this can happen when part of the invoice history has been deleted. The same check applies to return documents.

An invoice with a cancellation or a posted credit memo whose **Applies-to Doc. No.** identifies it shows **Review corrections** and hides the amount. Later customer/vendor ledger applications and unrelated standalone credits are not traced or netted. If the charge's source is itself a credit memo, the amount uses the opposite sign to its source line. This field is not a net receivables/payables or payment balance. See [Review financial allocation](posted-transport-orders.md#review-financial-allocation) for an example and the status definitions.

## Allocate a charge

1. Select the charge line.
2. Choose **Show Assignment**.
3. Choose a suggestion method:
   - **Equally**,
   - **By Distance**,
   - **By Weight**,
   - **By Volume**,
   - **By Footage**,
   - **By Number of Logistic Units**.
4. Review **Amount to Assign**, excluding VAT, on each row.
5. Adjust amounts manually if needed.
6. Choose **Apply** if the allocation must be pushed to source document item-charge assignments.
7. Confirm that the remaining amount is zero.

The suggestion buttons divide the amount between Transport Requests and stops. **Apply** then divides each request's share between its posted item lines, using **Default Item Charge Assignment Type** in TMS Setup. Multiple chargeable stops for the same request are combined for this second step.

Each new suggestion uses the current stops with **Chargeable** enabled and a valid Transport Request. A successful suggestion removes assignments for excluded or deleted stops and includes newly eligible stops. For example, if a purchase charge of 100 was divided 50/50 between A and B, clearing **Chargeable** on B and choosing **Equally** assigns all 100 to A. If no eligible stops remain, the suggestion stops with a message and keeps the previous allocation.

Opening a purchase allocation with a nonzero assigned total preserves saved manual amounts, including a share for a stop that has since become ineligible. When the assigned total is zero, opening the page can suggest an allocation using the default method. Review and suggest the allocation again after changing the route. **Apply** rejects a nonzero share whose stop is missing, no longer chargeable, or linked to a different request; it does not silently redistribute that share. You can also clear that share and adjust the remaining eligible rows manually. A successful suggestion replaces manual amounts, while retaining the saved measures of existing eligible rows, including a manually entered Distance.

**Default Charge Assignment Type** in TMS Setup offers the same six methods listed above. By Amount is available only for **Default Item Charge Assignment Type**, at the second level. If an older setup still has By Amount selected for the first level, change it to a supported method; the existing setting and allocations are not changed automatically.

For a charge linked to an open purchase or sales document, suggestions use that document's currency and its **Amount Rounding Precision**. A charge without a source link uses its own currency; a blank currency code uses the local currency settings. Invoice total rounding settings do not determine the precision of the shares. For example, 100 divided equally between three stops in a currency with amount precision 1 produces two shares of 33 and one of 34.

Each suggestion uses the remaining amount and the remaining number of stops or distribution basis. This keeps rounded shares within the available amount. For example, 0.02 divided equally between four stops at precision 0.01 produces two shares of 0.01 and two zero shares. The exact stop receiving a rounding remainder depends on the assignment line order. With a weighted method, a stop with a zero basis receives zero; the last stop with a positive basis receives the remaining amount. Negative charges follow the same rule with negative nonzero shares. A negative distribution basis is rejected before existing shares are cleared. If all basis values are zero, the suggestion leaves the existing allocation unchanged.

Before replacing an allocation, suggestions check that the linked document's quantity, amount, and currency still match the transport charge, using the same check as Apply. If they differ, choose **Update** and review the charge before suggesting again. A total that is incompatible with the currency's amount precision must also be updated or corrected first. Existing allocations are not automatically rounded or recalculated by an upgrade; review and suggest them again when needed.

For **By Weight** and **By Volume**, Apply uses the saved total weight or volume of each Transport Request line in the common base unit. These totals reflect **Qty. to Transport**, including any manually adjusted weight or volume. A line with zero Qty. to Transport receives no share. For example, if a request carries 10 units from a posted line of 100 and 10 units from another posted line of 10, and both units weigh the same, Apply divides the request's freight cost equally between them. The full posted quantities do not determine this split.

Apply preserves the charge quantity and amount, including quantities other than one. It first allocates each request's monetary amount to its item lines, then calculates the corresponding charge quantities across the complete source line. It checks the totals and each request's amount before and after the standard Business Central recalculation. If the linked document has changed, use **Update** and review the allocation before applying it again. If the selected item amounts cannot be represented at the document's quantity and currency precision, Apply stops and leaves the previous item-charge assignment intact.

TMS Apply does not support purchase item charges with non-deductible VAT included in item cost and leaves existing assignments unchanged. Opening the standard Business Central assignment page, or suggesting a new distribution over old rows, does not necessarily reinitialize their unit cost. For a completely unposted charge, remove the old assignment rows in Business Central and select the source item lines again to initialize new rows. Review the quantity, unit cost, assigned amount, and treatment of non-deductible VAT before posting. Do not use this procedure to change posted assignments.

## Example: allocate freight by gross weight

Two requests each delivered one posted sales shipment line. Their chargeable stops account for 300 kg and 200 kg respectively. The carrier charged 500.00 excluding VAT.

| Posted shipment line | Gross weight carried | Share | Assigned amount |
|---|---:|---:|---:|
| Line 10000 | 300 kg | 60% | 300.00 |
| Line 20000 | 200 kg | 40% | 200.00 |
| Total | 500 kg | 100% | 500.00 |

Steps:

1. Use a purchase transport charge of 500.00 linked to the carrier's open Purchase Invoice.
2. Choose **Show Assignment**.
3. Choose **By Weight**.
4. Review the suggested amounts.
5. Choose **Apply** when the assignment must update the linked source document item-charge assignment.

## Choosing an allocation method

| Method | Use it when | Watch for |
|---|---|---|
| **Equally** | Each request or source line should carry the same cost share. | Small and large shipments receive the same amount. |
| **By Distance** | Cost should follow route distance or drop distance. | Run **Get Transport Time & Distance** or **Update Distances** first. |
| **By Weight** | Freight cost is mostly driven by gross weight. | Item weights must be maintained. |
| **By Volume** | Truck space is driven more by cube than by weight. | Item volume must be maintained. |
| **By Footage** | Floor space or linear loading is the key constraint. | Footage data must be maintained consistently. |
| **By Number of Logistic Units** | Pallets, crates, or other unit counts drive the cost split. | Estimated or actual logistic unit quantities must be reliable. |

![Transport charge allocation lines](resources/transport-charges/screenshot-transport-charge-allocation-lines.png)

## Why posting can be blocked

Transport Order posting checks the source link on every charge line. The required next step depends on the linked document.

| Blocker | What to fix |
|---|---|
| A charge has no active source link | On a carrier charge, create a self-billing purchase document. On a sales charge, create the invoice or add the charge to a linked Sales Order. |
| The charge still points to an unposted sales, transfer, or purchase order line | Post the relevant source document. For a purchase order, post the receipt so the charge points to the posted receipt line. |
| A charge points to an open Purchase Invoice | Check that the linked invoice line still exists. The Transport Order can be posted before that invoice. |

For item-charge allocation, open **Show Assignment**, check **Rem. to Assign**, and choose **Apply** on the charge linked to the open purchase or sales line. The financial document uses these assignments when it posts.

## Purchase charge actions

| Action | Use it for |
|---|---|
| **Add Carrier Invoice Lines** | Select purchase invoice item-charge lines for assignment by drop |
| **Create Self-Billing Invoice** | Create a purchase invoice for the carrier or carrier agent |
| **Create Self-Billing Purchase Order** | Create a purchase order for the carrier or carrier agent |

Carrier purchase charges can be linked to Purchase Invoice lines selected with **Add Carrier Invoice Lines**, or to self-billing Purchase Orders created directly from the Transport Order. Existing Purchase Order lines are not selected through **Add Carrier Invoice Lines**.

**Add Carrier Invoice Lines** keeps the selected line's quantity and document currency. Price and Amount use the same basis as **Update**: values excluding included VAT, with line and invoice discounts and VAT rounding differences reflected in Amount. The vendor card's default currency does not replace the invoice currency. Amount (LCY) is calculated separately using the invoice's currency factor.

When Business Central recreates the lines of a linked purchase document, for example after changing its VAT business posting group, TMS keeps the charge linked to the new line and reads its price and amount excluding VAT. Existing TMS allocations are preserved if the final quantity, amount excluding VAT, and currency are unchanged. If this basis changes, the allocations are cleared for review. For example, changing between two VAT posting groups with the same 20% rate keeps a charge of 100 excluding VAT and its allocation when the invoice price remains 120 including VAT.

This protection applies to future recreations. **Update** can correct the price of an existing linked charge, but allocations already cleared by an earlier recreation must be entered again.

For **Create Self-Billing Invoice** and **Create Self-Billing Purchase Order**, all included charge lines must be purchase charges for the same vendor and have the same currency code. The new document uses that currency, including a blank code for LCY, regardless of the vendor's default currency. A selection containing different currencies cannot create a document.

After you confirm creation, these actions read the selected charges and use their current values. Changes to amounts, vendor, or currency made while the confirmation was open are used if the current selection still meets the requirements above. If a selected charge is already linked to a document, creation stops and the existing link is kept. Any error rolls back the document and links created by this operation. Cancelling the confirmation creates nothing.

## Links from purchase documents

Select **Source No.** on a linked purchase charge to open its purchase document. You can delete an unposted Purchase Invoice using the standard delete action, subject to Business Central's normal checks. Deleting the invoice also removes its linked charges and assignments from open Transport Orders. Posted Transport Charge history is retained with its source link marked inactive. Deleting just one purchase line affects only that line's linked charges; the invoice and its other lines remain.

The **Transport Charge Links** column is available on the lines of both open and posted Purchase Invoices:

- a blank value means that no active charge link exists;
- the number is the count of linked Transport Charge lines;
- select the number to open the related Transport Order;
- an open link opens an open Transport Order, and a posted link opens a posted Transport Order;
- simultaneous links to both open and posted Transport Orders are treated as inconsistent duplicate assignments and must be corrected.

For a charge linked directly to a Purchase Invoice, the link supports either posting order:

1. If the Purchase Invoice is posted first, the open Transport Charge link moves from the Purchase Invoice line to the corresponding posted Purchase Invoice line.
2. If the Transport Order is posted first, the link moves with the charge into posted Transport Order history. The open Purchase Invoice continues to show it, and posting that invoice later moves the posted charge link to the posted Purchase Invoice line.

Only source-link metadata is updated in posted Transport Charge history. Posted charge quantity, price, amount, Amount (LCY), currency, description, and assignments remain unchanged.

## Sales charge actions

| Action | Use it for |
|---|---|
| **Suggest Sales Charges Lines** | Suggest re-billing to the payer of the transported sales documents, based on allocated transport cost |
| **Add Charge to Linked Sales** | Add a charge line to a linked sales order with the same Bill-to Customer and currency |
| **Create Sales Invoice** | Create a separate sales invoice for the transportation payer |

For sales charges, **Customer/Vendor Name** identifies the **Bill-to Customer**, the account that must pay for transportation. It can differ from the **Sell-to Customer** receiving the goods. For example, orders for two stores can both be billed to their head office. A transport charge for that head office can use either linked order when its currency matches.

For **Create Sales Invoice**, all included, unlinked sales charges for the payer must have the same currency code. Both Sell-to and Bill-to on this separate freight invoice are set to the selected payer. The payer's own default Bill-to does not redirect the invoice to another account. The invoice uses the charge currency, including a blank code for LCY, regardless of the customer's default currency. Already linked charges are not included. Different currencies block creation before an invoice is created.

For **Add Charge to Linked Sales**, only existing linked Sales Orders with the same Bill-to Customer and currency are offered. One matching order is selected automatically; several matching orders open a selection list. If none match, the action explains why a suitable order is unavailable. The confirmation shows the order, Sell-to Customer, payer, amount, and currency. The payer and currency are checked again before reopening the order or adding a line; the order's customer and currency are not changed.

Sales charge **Price** and **Amount** in TMS exclude VAT. When the selected Sales Order has **Prices Including VAT** enabled, the action converts both values to the order's price basis using the VAT settings of the new item-charge line. These settings come from the order's VAT business posting group and the selected charge's VAT product posting group. With normal VAT at 20%, a charge of 100 excluding VAT creates a line for 120 including VAT. A discount already reflected in the charge amount is preserved, subject to the currency's price and amount precision. The order's **Prices Including VAT** setting is retained. **Create Sales Invoice** continues to create a separate invoice with prices excluding VAT.

For a document with a currency code, rounding settings come from that currency. A blank currency code uses **General Ledger Setup**. Unit prices and line amounts use their separate rounding precisions. Before linking the new line, TMS also checks the standard VAT-group calculation, including **VAT Rounding Type** and the existing lines. If rounding would change the charge's amount excluding VAT or its value on synchronization, creation fails with an explanation instead of silently changing the charge. Review the document's tax and rounding setup in that case. Invoice rounding of the document total remains a separate Business Central operation.

Existing sales lines are not automatically corrected by this change. Review charges previously added to VAT-inclusive orders against their intended amount excluding VAT. **Update** reads the current source line; it cannot restore an intended amount that was entered incorrectly in that line. Correct the source document through the appropriate Business Central process, then synchronize and review the TMS allocation.

For **Suggest Sales Charges Lines**, the payer comes from the actual sales document linked to each Transport Request, including supported posted sales sources. Current defaults on the goods recipient's customer card do not override that document. If the request has no sales source, the recipient's default Bill-to Customer is used, or the recipient itself if no default is set. Each payer must have the same default currency as the purchase charge. All payers and currencies are checked before creating any sales charges. If any currency differs, no sales charges are created for that purchase charge. Each new charge retains the original request/stop allocation; sharing a payer does not redistribute one recipient's cost to other recipients.

Sales **Show Assignment** selects requests by the Bill-to Customer of their sales sources, so different goods recipients can share one payer. **Apply** checks both the charge document's payer and the payer of every request receiving an amount before replacing any item-charge assignments. Existing requirements for posted shipment/return-receipt source lines still apply. Use TMS Apply for allocation across recipients with a common payer; the standard Business Central assignment lookup can be limited to the Sell-to Customer.

A single Transport Request containing sales documents with different Bill-to Customers cannot be assigned or suggested as one sales-charge share. Separate that request by payer first. The action reports the conflicting accounts instead of choosing one of them.

**Update** does not silently change a linked charge's payer. A mismatch with its source document must be corrected explicitly. Changing Bill-to on a sales document is blocked when it conflicts with an active linked sales charge; posting checks the linked charge accounts again.

For a Sales Order, this protection also covers freight that has moved to a shipment link but has not yet been fully invoiced, including when the Transport Order is already posted.

When a standalone Sales Invoice or Sales Credit Memo is posted, its charge link moves to the exact posted financial line, including when posting also creates a shipment or return receipt. This preserves financial traceability without changing the saved amounts of a posted Transport Order. Sales Order and Transport Request source-link behavior is unchanged. Older standalone shipment-only charge links may show **Unavailable** in posted history if their financial line cannot be resolved reliably.

Existing charges are not automatically reassigned to a new payer. Review older unlinked sales charges that used the goods recipient as their account and refresh their allocation after correcting the payer. For a linked mismatch, review both the TMS charge and the source document before correcting the relationship. Removing a TMS link does not delete the source sales line. Posted charge history is not rewritten.

These actions do not convert amounts between currencies. A blank currency code always means LCY. **Amount (LCY)** does not enable re-billing into another currency.

## Good to know

- Use **Update Distances** in the assignment page when distance-based allocation depends on current route data.
- Choosing another suggestion method replaces the current shares. To remove all shares for manual entry, choose **Clear Amount to Assign**.
- Use **Show Item Charge Assignment** to inspect the Business Central item-charge distribution.
- An active charge linked to an existing open Purchase Invoice line does not block Transport Order posting; the link is preserved for later invoice posting.
- A charge linked to a Purchase Order must first move through the standard purchase receipt posting flow before the Transport Order can be posted.
- A self-billing Purchase Order link is managed from the Transport Order charge. After receipt posting, its source points to the posted purchase receipt; it is not automatically redirected to a later posted Purchase Invoice.

## Troubleshooting

| Problem | What to check |
|---|---|
| **Rem. to Assign** is not zero | Open **Show Assignment** and adjust the shares until the assigned total equals the charge amount. |
| Suggestion or Apply reports that the source quantity, amount, or currency has changed | Choose **Update**, review the charge, then suggest or apply the allocation again. |
| Suggestion reports that the charge amount does not match the currency precision | Update a linked charge from its source document, or correct an unlinked charge's amount for its selected currency, then suggest again. |
| Apply cannot preserve a request's amount at Business Central precision | Review small shares and the charge quantity. Adjust the allocation; the previous item-charge assignment is retained when Apply fails. |
| Apply reports a zero weight or volume basis | Check Qty. to Transport and the saved weights or volumes on the Transport Request lines. Select another item-charge assignment method if those measures are unavailable. |
| Distance allocation looks wrong | Run **Get Transport Time & Distance** or **Update Distances** before suggesting by distance. |
| Self-billing document is not created | Check carrier vendor setup, charge type, source link, and required Business Central purchase setup. |
| Sales rebilling is not created | Check customer, source sales document status, charge type, and item charge setup. For **Suggest Sales Charges Lines**, also check that every assigned customer's default currency matches the purchase charge. |
| Sales invoice creation reports different currencies | Review the unlinked sales charges for the customer. All included charges must use one currency; a blank code means LCY. |
| A charge cannot be added to a linked Sales Order | Check that the charge and selected order have the same currency. The action does not change the order's currency or convert the charge amount. |
| Transport Order posting is blocked | Resolve charge lines where the source link is inactive or where linked sales, purchase, or transfer charge lines are still unposted. |

## Related

- [Transport Order](transportorder.md)
- [Carrier Selection](carrierselection.md)
- [Carrier Rates](carrier-rates.md)
- [TMS Setup](setup.md)
