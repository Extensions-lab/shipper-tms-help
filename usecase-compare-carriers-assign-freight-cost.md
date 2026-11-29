---
title: "Use Case: Compare Carriers and Assign Freight Cost"
description: "Compare carrier rates, apply a carrier, and allocate freight cost on a Transport Order."
---

# Use case: Compare carriers and assign freight cost

## Goal

Compare carrier quotes, create the carrier's purchase charges, and distribute the cost to the goods on the trip.

![Carrier comparison use case](resources/usecases/screenshot-usecase-carrier-selection.png)

## When to use it

Use this flow when carrier freight charges must be visible on the Transport Order and assigned to source document lines.

## Before you start

- The Transport Order is **Open** and has route stops. **Carrier Selection Enabled** is on in TMS Setup.
- To create purchase charges from the quote, turn on **Auto Create Charge Line** and use a carrier linked to a vendor. Map each nonzero rate component you expect to an item charge. [Carrier Rate Type Mapping](carrier-rate-type-mapping.md)

## Steps

1. On the Transport Order, choose **Carrier Selection**. Compare **Matched Rate Legs** and **Missing Rate Legs** before comparing prices. A low total may cover only part of the trip.
2. Review the cost breakdown and confirm your carrier. A matching rate can contribute its **Flat Fee** once alongside distance and stop charges. [Carrier Rates](carrier-rates.md#main-pricing-fields)
3. In **Charges**, check the vendor, currency and amount excluding VAT on the new purchase lines. Selecting the carrier again with automatic charge creation enabled adds another set of nonzero charges.
4. For self-billing, select the unlinked purchase charges for one vendor and currency. Choose **Create Self-Billing Invoice** to link them to an open Purchase Invoice.
5. On each charge, choose **Show Assignment**. Select a method such as **By Weight** to split the amount among chargeable stops. Review the share for each request and adjust it until **Rem. to Assign** is zero.
6. Once the goods have posted, choose **Apply** to distribute each request's share to its eligible posted item lines. Review the resulting assignments on the open carrier invoice. [Transport charge allocation](transport-charges.md#allocate-a-charge)

## Expected result

- The carrier is assigned to the order.
- Freight charge lines show assigned amounts.
- Required source document item-charge assignments are updated.

## What to do next

If the trip is posted before the carrier invoice, open the Posted Transport Order after invoicing. In **Charges**, check **Allocated and Posted** and **Financial Allocation Status**. Select the amount to review the supporting Value Entries. [Posted financial allocation](posted-transport-orders.md#review-financial-allocation)

## Common errors

| Problem | What to check |
|---|---|
| Carrier rate does not match | Carrier Selection uses country/region code, county, city, and post code. Region Code is not used by the current matching logic. |
| Auto charge line is missing | **Auto Create Charge Line**, carrier **Source Type** = Vendor, carrier **Source No.**, and [Carrier Rate Type Mapping](carrier-rate-type-mapping.md) |
| A suggestion includes an unexpected stop | Review **Chargeable** on the route, then run the suggestion again. This replaces the previous shares. |
| **Apply** reports a change in quantity, amount or currency | Choose **Update** in **Charges**, review the new amount, then suggest and apply the allocation again. |

## Related

- [Carrier Selection](carrierselection.md)
- [Carrier Rate Type Mapping](carrier-rate-type-mapping.md)
- [Transport Charges](transport-charges.md)
- [Transport Order](transportorder.md)
