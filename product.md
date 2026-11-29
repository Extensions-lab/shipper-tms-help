---
title: "Products"
description: "Maintain TMS product records for freight classification, weight, and volume when your process uses the Products list in Shipper TMS."
---

# Products

Use **Products** to maintain shipment-related product characteristics inside Shipper TMS.

![Products list with transport attributes](resources/product/screenshot-product-list.png)

This page is mainly useful when your transportation process needs a dedicated TMS product list for:

- freight classification,
- GTIN storage,
- gross and net weight,
- volume and dimensions.

## How to work in this page

Use the Products list only if your process uses TMS-specific product master data.

1. Create one product row per transport-specific product definition.
2. Fill **Code** and **Description**.
3. Fill **Unit of Measure Code** and **Freight Class** if they are used in your process.
4. Fill **GTIN** if barcode or EDI references are needed.
5. Enter gross and net weight values.
6. Choose **Volume Unit of Measure**, or leave it blank to use the base volume unit from **Logistic Units Setup**.
7. Enter volume directly, or enter length, width, and height so volume can be calculated.
8. Use **Blocked** when the product should no longer be used.

## Blocking a product

Enable **Blocked** to prevent new use of a product in logistic-unit contents. Blocked products are excluded from the product lookup on a logistic-unit line. Entering the code directly or saving a line through the API also enforces the restriction.

| Operation | When the product is blocked |
|---|---|
| Add a new line, including in an existing logistic unit | Not allowed |
| Replace a line's product with the blocked product | Not allowed |
| Increase the quantity of an existing product line | Not allowed |
| Keep the same product and quantity, or revalidate its code | Allowed |
| Edit the description, reduce the quantity, or delete the line | Allowed, subject to the usual logistic-unit restrictions |

The quantity check uses the saved line and applies to both quantity and base quantity. After reducing a blocked product's quantity and saving the line, increasing it again is not allowed while the product remains blocked.

Blocking does not remove existing contents or change posted history. Restrictions on lines linked to source documents still apply. The administrative **Products** list continues to show blocked products so that you can review or unblock them.

## Changing a product code

Change **Code** in the Products list to rename a product. Existing logistic-unit lines of type **Product** follow the new code, preserving their quantities, descriptions, weights, and volumes. Subsequent quantity changes use the renamed product for recalculation.

Renaming does not unblock a product or remove restrictions on linked logistic-unit lines. A code already used by another product cannot be selected. Posted history is not rewritten.

References left with an old code by a rename performed before this correction are not repaired automatically. Review any such references separately.

## Volume and dimensions

Base weight and volume headings use the units from **Logistic Units Setup**. After changing and saving a base unit there, reopen **Products** to display the updated headings alongside the converted base values. You can remain in the same company and session.

Enter **Length**, **Width**, and **Height** in the **Base Linear Unit of Measure** configured in **Logistic Units Setup**. The commercial **Unit of Measure Code**, such as PCS or BOX, does not define the unit for these dimensions.

Changing any dimension calculates the volume of one product, converts it into the selected volume unit using its configured rounding precision, and updates the base volume. A blank product volume unit means the base volume unit from **Logistic Units Setup**.

For example, with M3 as the base volume unit:

| Base linear unit | Dimensions | Product volume unit | Product volume | Base volume |
|---|---|---|---|---|
| CM | 100 x 100 x 100 | M3 or blank | 1 M3 | 1 M3 |
| M | 1 x 1 x 1 | L | 1000 L | 1 M3 |

Changing **Volume Unit of Measure** converts the displayed volume while preserving the stored base volume. For example, changing M3 to L changes 1 M3 to 1000 L; it does not change the physical volume. This also preserves a manually corrected base volume and does not recalculate from dimensions.

- Entering **Volume** directly clears length, width, and height.
- Editing the base volume preserves the dimensions.
- Editing a dimension recalculates the volume and replaces any manual volume correction. If any dimension is zero, the calculated volume is zero.

Previously saved incorrect volumes are not repaired automatically. Changing a product's measurements does not automatically refresh existing logistic-unit contents or posted documents. Review those records separately; changing the volume unit alone preserves the existing base value, even if that value needs correction.

## When to use this page

Use **Products** if your company maintains transport-specific product attributes directly in Shipper TMS.

If your business already manages all required shipping characteristics in the main Business Central item master and does not use the TMS product list directly, this page may only be needed by administrators.

## Key fields

| Field | Why it matters |
|---|---|
| **Code** | Product identifier in TMS |
| **Description** | Product description |
| **Unit of Measure Code** | Base commercial unit |
| **Freight Class** | Freight or handling classification |
| **GTIN** | Barcode/EDI identifier |
| **Gross Weight** / **Net Weight** | Weight used for planning and reporting |
| **Volume Unit of Measure** | Unit for the product volume; blank means the base volume unit |
| **Volume** | Space requirement in the selected or base volume unit |
| **Volume (base)** | Stored volume in the base volume unit used by logistic-unit contents |
| **Length / Width / Height** | Optional dimensions in the base linear unit from Logistic Units Setup |
| **Blocked** | Prevents use of the product in new work |

## Related

- [Transportation Conditions](transportationconditions.md)
- [Transport Request](transportrequest.md)
- [Transport Order](transportorder.md)
