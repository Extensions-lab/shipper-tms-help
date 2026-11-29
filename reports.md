---
title: "Reports and Documents"
description: "Print operational transport documents such as Loading Manifest, Packing List, Bill Of Lading, Delivery Note, and CMR Blank."
---

# Reports and documents

Shipper TMS prints transport documents from the **Transport Order** page.

Use these documents for the warehouse, the driver, the carrier, and the consignee.

![Transport Order report actions](resources/reports/screenshot-transport-order-report-actions.png)

## How to work with print actions

Use report actions from the Transport Order after the trip has enough data to print meaningful documents.

1. Open the [Transport Order](transportorder.md).
2. Review carrier, vehicle, driver, route stops, and request lines.
3. Choose the document you need:
   - **Loading Manifest** for warehouse loading,
   - **Packing List** for cargo details by drop,
   - **Bill Of Lading** for shipment handover,
   - **Delivery Note** for delivery confirmation,
   - **Summary Delivery Notes** for the driver route summary,
   - **Returns** for returned goods,
   - **CMR Blank** for pre-printed CMR forms.
4. Preview the output if your Business Central environment offers preview.
5. Print or send the document according to your company process.
6. If the wrong layout prints, ask an administrator to review **Shipper TMS - Report Selection**. For **Email Loading Manifest**, also check the receiving vendor's **Document Layouts**.

Expected result:

- The document uses the current Transport Order data: route stops, carrier, vehicle, driver, and request lines.
- Ordinary printing uses the global TMS report selection for the chosen document category.

## Where to print them

1. Open a **Transport Order**.
2. Use the print actions on the page.
3. The actual output follows your current **Report Selection** setup.

## Available documents

| Document | Use it for |
|---|---|
| **Loading Manifest** | Driver and warehouse loading instructions |
| **Email Loading Manifest** | Send the loading manifest to the vendor in **Pay-to Vendor No.** on the Transport Order |
| **Packing List** | Per-drop cargo summary |
| **Bill Of Lading** | Shipment handover and route document |
| **Delivery Note** | Goods delivered to the consignee |
| **Summary Delivery Notes** | Multi-stop driver summary |
| **Returns** | Returned goods process |
| **CMR Blank** | Pre-printed CMR form completion |

## Choose reports and layouts

Open **Shipper TMS Setup → Reports → Report Selections**, or search for **Shipper TMS - Report Selection**. The page opens with **Loading Manifest** when no saved choice or document filter applies. **Usage** selects one document category; changing it shows that category's report rows.

| Usage | Standard reports, in sequence |
|---|---|
| **Loading Manifest** | Loading Manifest |
| **Packing List** | Packing List |
| **Bill of Lading** | Bill of Lading |
| **Summary** | Summary Delivery Notes |
| **Delivery Note** | Delivery Note By Drop |
| **Returns** | Returns |
| **CMR** | Blank CMR |

Choose a **Report ID**, then use **Report Layout** to select the layout for that row. **Sequence** controls the printing order when a category contains several reports. The standard **Delivery Note** setup contains only **Delivery Note By Drop**; the previous Delivery Note report is no longer included.

Customer and vendor **Document Layouts** offer all seven TMS usages. **Copy from Report Selection** includes the standard Business Central usages and the seven TMS usages. On the customer page, **Copy from TMS Report Selection** copies just the seven TMS categories.

Ordinary print actions use the common reports and layouts configured in **Shipper TMS - Report Selection**. If you assign a custom report, its input must match the category. **Packing List** and **Bill Of Lading** pass the current order's unloading lines together. The other five categories, including **Delivery Note**, pass the Transport Order header.

**Email Loading Manifest** requires **Pay-to Vendor No.** on the Transport Order. It uses that vendor's document settings, with the global Loading Manifest selection as the fallback.

## Defaults and updates

**Shipper TMS Setup → Reports → Set default reports** restores the standard report IDs in their default sequence positions. Additional sequence rows remain, except assignments of the discontinued Delivery Note report in the former and current Delivery Note categories. A layout choice remains when that position already contains the same report; replacing the report can clear layout settings that belong to the previous report. Review the resulting rows before printing.

Installation, updates, and reinstalls remove assignments of the discontinued Delivery Note report in its former and current categories, then fill entirely empty TMS categories. Other report choices and layouts are preserved. Updating from the earlier report categories moves the remaining global and customer/vendor selections to the new categories and combines both former Delivery Note categories. Migrated global selections receive sequential numbers starting at 1 in an empty category or after its existing highest number. Existing target rows remain unchanged. You can adjust **Sequence** afterward if a different printing order is needed.

After an update, **Delivery Note** uses By Drop as its standard report. Layouts for the discontinued report are not transferred to By Drop because the report datasets differ. An account whose only assignment was the discontinued report uses the global selection after cleanup. If the update reports conflicting **Use for Email Body** rows among the remaining reports, keep only one email-body selection across the rows being combined, then retry the update.

## Good to know

- In the supplied **Packing List** and **Bill Of Lading** layouts, **Delivery No** shows the Transport Order number.
- The supplied **Delivery Note** layout includes the saved unloading city next to the postal code. If the saved city is empty, the city field remains empty.
- **Packing List** and **Bill Of Lading** preserve fractional quantities in the total for each Transport Request at a delivery stop. For example, two lines of 0.75 KG total 1.5. Whole quantities print without trailing decimal zeros, and fractions use up to five decimal places with the report's regional separators.
- In **Packing List**, clearing **Show Items** hides the item details and keeps the quantity total.
- Review report and layout choices before using **Set default reports**, particularly when a category contains custom or additional reports.
- **CMR No.** can be generated from the number series configured in setup.
- If your company uses custom layouts, the printed result depends on the active report selection.
- **Email Loading Manifest** uses the current Transport Order's **Pay-to Vendor No.**, its document-layout settings, and the global Loading Manifest selection as the fallback. Review the carrier/vendor contact setup before relying on email delivery in production.

## Troubleshooting

| Problem | What to check |
|---|---|
| The wrong layout prints | Review the global **Shipper TMS - Report Selection**. For Email Loading Manifest, also check the receiving vendor's Document Layouts. Use **Set default reports** only when you intend to restore the standard report IDs. |
| Delivery Note prints several reports | The standard setup contains only By Drop. Review additional sequence rows in the global Delivery Note setup. |
| Cargo appears on the order but no Packing List or Bill Of Lading prints | Check for an unloading line in **Route Stops and Actions**. With only loading lines, neither print action starts a report. Cargo assigned to a request without an unloading stop is still visible in **Cargo Details**. |
| CMR number is missing | Fill **CMR Nos.** in TMS Setup before assigning or printing CMR numbers. |
| A printed document misses route or load details | Review Transport Order route stops, request lines, carrier, vehicle, and driver before printing. |
| A user cannot print | Check Business Central report permissions and Shipper TMS user permissions. |

## Related

- [Transport Order](transportorder.md)
- [TMS Setup](setup.md)
