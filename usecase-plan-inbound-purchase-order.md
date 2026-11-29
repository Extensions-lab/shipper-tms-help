---
title: "Use Case: Plan an Inbound Pickup from a Purchase Order"
description: "Create transport demand from a Purchase Order and plan the inbound pickup."
---

# Use case: Plan an inbound pickup from a Purchase Order

## Goal

Plan inbound vendor pickup or receipt transportation from a Purchase Order.

## When to use it

Use this flow when your company controls the inbound transportation from the vendor to your receiving location.

![Inbound and outbound Transport Request flow](resources/transportrequest/tr1.png)

## Before you start

- The Purchase Order has eligible item lines.
- Vendor, order address, receiving location, and company address data are complete for the endpoints you use.
- If the company address is the destination for a line with a blank **Location Code**, check the company Map Location. For an explicit delivery address, check **Destination Map Location** on the order.
- Receiving locations are configured if warehouse receipts will be created.

## Steps

1. On the Purchase Order, select the **Ship-to** destination. Under **Transportation** > **Route**, review **Geographic Zone Code**, **Route No.** and **Route sequence**. Selecting a location or customer supplies defaults. Choosing **Default (Company Address)** or **Custom Address** clears these fields so you can enter the plan for this pickup. [Purchase zone and route](transportrequest.md#purchase-zone-and-route)
2. Release the Purchase Order. If release created a request, open it with **Transport Requests**. Otherwise, choose **Create Transport Request** for the remaining eligible quantities.
3. Check the request's pickup and delivery addresses. If the lines go to different warehouses in company-address mode, each resulting request still uses the planning fields saved on the order.
4. Confirm shipper, consignee, load date/time, and unload date/time.
5. If the request is **Open**, choose **Release**.
6. Assign the request to a new or existing Transport Order.
7. Review route stops and calculate distance if needed.
8. Release the Transport Order.
9. If the location requires receive handling, choose **Create Warehouse Documents**.

## Expected result

- The Purchase Order is linked to transport demand.
- The inbound request is planned on a Transport Order.
- Warehouse receipts can be created for supported Purchase Order lines when warehouse setup requires them.

## What to do next

Start execution, publish to telematics if used, or process the warehouse receipt.

## Common errors

| Problem | What to check |
|---|---|
| No request is created | Purchase Order status, item lines, remaining quantities, and address setup |
| The delivery point is wrong | Check the order's **Ship-to** selection and **Destination Map Location**. In company-address mode, also check the line's **Location Code**. |
| Drop shipment lines are skipped | Create the Transport Request from the Sales Order for drop shipment demand |
| Warehouse receipt is not created | Transport Order status, source line support, location receive handling, and outstanding warehouse quantity |
| Distance is blank | Map provider setup and map locations for both endpoints |

## Related

- [Source Documents](source-documents.md)
- [Warehouse Documents](warehouse-documents.md)
- [Transport Order](transportorder.md)
