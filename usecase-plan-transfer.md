---
title: "Use Case: Plan a Transfer Between Locations"
description: "Create transport demand from a Transfer Order and plan movement between company locations."
---

# Use case: Plan a transfer between locations

## Goal

Plan transportation for goods moving between two Business Central locations.

## When to use it

Use this flow when a released Transfer Order needs transport planning before execution.

![Transfer planning route concept](resources/transportrequest/tr2.png)

## Before you start

- Transfer-from and transfer-to locations have usable address or map location data.
- If your company creates requests on release, check **Auto Create Transport Request for Transfer** in **Shipper TMS Setup**.

## Steps

1. On the **Open** Transfer Order, check the zone and route as described below. Release the Transfer Order when the details are correct.
2. If release created a request, choose **Transport Requests** to open it. To plan remaining quantities manually, choose **Create Transport Request**. For a partial load, use **Transport Request Planning** and enter the **Qty. to Add**.
3. Review the request's loading and unloading locations, dates and times. Release the request if it is **Open**.
4. Assign the request to a Transport Order. Plan its carrier, vehicle, driver and route, then release the Transport Order.

## Review zone and route

Before releasing the Transfer Order, review its common **Geographic Zone Code**, **Route No.**, and **Route sequence**. **Transfer Planning Source** in [TMS Setup](setup.md#transfer-planning-defaults) determines whether changing **Transfer-from Location** or **Transfer-to Location** supplies these defaults. The default is **Transfer-from Location**.

The **Transfer Orders** list shows the common **Geographic Zone Code** and **Route No.**. **Route sequence** is also available as a column, hidden by default.

Edit the common fields in **Transportation** under **Route** while the order is **Open** and Business Central still allows changes to the transfer fields, before partial shipment. The new Transport Request copies the saved values, including a blank zone or route and a zero sequence. A later change to **Transfer Planning Source** applies the next time the selected warehouse changes. Posted Transfer Shipments and Posted Transfer Receipts display the common values saved at posting.

## Expected result

On the Transfer Order, **Transportation Status** shows planning progress. Choose **Transport Requests** or **Transport Orders** to open active documents. Once there is no active Transport Order, choose the **Transportation Documents** field to open linked posted Transport Orders.

## What to do next

If the **Transfer-from** location requires warehouse shipment handling, choose **Create Warehouse Documents** on the Released Transport Order and process the shipment. If the **Transfer-to** location requires warehouse receipt handling, run the action again after each partial shipment posts. The new receipt covers the trip's available quantity in transit. Shipment and receipt grouping each follow their own setting in TMS Setup. [Warehouse Documents](warehouse-documents.md#transfer-orders)

## Common errors

| Problem | What to check |
|---|---|
| Where can I open transport documents for this transfer? | Use the **Transport** actions or the **Transportation Documents** field on the Transfer Order. The posted transfer shipment and receipt cards show the saved planning fields. |
| Transfer warehouse document is not created | Check the warehouse handling setting at the corresponding end of the transfer and the quantity already covered by open warehouse lines. A receipt also requires a posted transfer shipment with goods still in transit for this trip. |
| Route endpoints are missing | Review transfer-from and transfer-to location address and map location data |

## Related

- [Source Documents](source-documents.md)
- [Transport Request](transportrequest.md)
- [Warehouse Documents](warehouse-documents.md)
