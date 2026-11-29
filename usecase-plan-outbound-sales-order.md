---
title: "Use Case: Plan an Outbound Delivery from a Sales Order"
description: "Create transport demand from a Sales Order and plan it into a Transport Order."
---

# Use case: Plan an outbound delivery from a Sales Order

## Goal

Move released Sales Order demand into transportation planning and prepare the delivery for execution.

## When to use it

Use this flow for customer deliveries where Sales Order item lines must be delivered from a warehouse, shipping location, or the company address.

![Sales Order source document actions for Shipper TMS](resources/source-documents/screenshot-sales-order-create-transport-request-action.png)

## Before you start

- The Sales Order has eligible item lines.
- If a line has no **Location Code**, **Company Information** has a **Default Map Location**.
- Customer, ship-to, location, and company address data are complete for the endpoints you use.
- TMS Setup has Transport Request and Transport Order number series.

## Steps

1. On the Sales Order, confirm the delivery address. Under **Transportation** > **Route**, review **Geographic Zone Code**, **Route No.** and **Route sequence**, then release the order. The request takes the planning values saved on the order, including a blank route or a zero sequence.
2. If release created a request, choose **Transport Requests** to open it. Otherwise, choose **Create Transport Request** for all remaining eligible quantities. For a partial delivery, use **Transport Request Planning** and enter **Qty. to Add** on the required lines.
3. Open the request and check its cargo and endpoints.
4. Fill load and unload date/time values if they were not defaulted.
5. If the request is **Open**, choose **Release**.
6. Open **Transport Requests** or **Transport Request Load Planning**.
7. Create or assign the request to a Transport Order.
8. On the Transport Order, review carrier, vehicle, driver, route stops, and charges.
9. Release the Transport Order when planning is complete.

## Expected result

- The Sales Order is linked to the Transport Request. After assignment, the request has status **Assigned**. Choose **Show Transport** on the request to open its Transport Order.
- The Transport Order is ready for warehouse, carrier, document, telematics, or execution work.

## What to do next

Use [Carrier Selection](carrierselection.md), [Warehouse Documents](warehouse-documents.md), or [Truck Load Management](truckloadmanagement.md), depending on how the delivery will be executed.

If you invoice a posted shipment before the trip is complete, choose **Get Shipment Lines** on the Sales Invoice. Releasing and posting the invoice keeps the existing request and its Transport Order assignment for those items. [Invoice a posted sales shipment before posting transport](source-documents.md#invoice-a-posted-sales-shipment-before-posting-transport)

## Common errors

| Problem | What to check |
|---|---|
| Create Transport Request is unavailable | Check that the Sales Order is **Released**, its **Transport Request Policy** permits manual creation and you have TMS access. |
| A line without Location Code fails | Company Information default Map Location |
| A drop shipment line fails | Linked Purchase Order line exists |
| Request cannot be released | Load and unload date/time values |
| Request does not appear in planning | Request status must be **Released** and not already **Assigned** |

## Related

- [Source Documents](source-documents.md)
- [Transport Request](transportrequest.md)
- [Transport Order](transportorder.md)
