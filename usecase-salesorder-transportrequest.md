---
title: "Use Case: Sales Order to Transport Request"
description: "Create a released Transport Request from a released Sales Order in Shipper TMS."
---

# Use case: Create a Transport Request from a Sales Order

## Scenario

You have a Sales Order that must be handed over to transportation planning.

Use this process for a normal outbound customer delivery when the whole remaining eligible quantity can become transport demand.

![Sales Order to Transport Request use case](resources/usecases/screenshot-usecase-sales-order-to-transport-request.png)

## Before you start

- The Sales Order must contain eligible item lines.
- Item lines can have **Location Code**. If they do not, **Company Information** must have a **Default Map Location**.
- For an unposted Sales Order card, the document must be **Released** before **Create Transport Request** is available.
- [TMS Setup](setup.md) must have **Transport Request Nos.** filled.
- Customer, ship-to, location, and company address data should be complete for the endpoints you use.
- Map locations should be configured if the planner needs distance, duration, or route display.

## Steps

1. Open **Sales Order**.
2. Create or review the item lines that need transportation.
3. Verify that each relevant line has either **Location Code** or that **Company Information** has a **Default Map Location**.
4. Under **Transportation** > **Route**, review **Geographic Zone Code**, **Route No.** and **Route sequence**. A new request copies these saved values, including a blank zone or route and a zero sequence.
5. Release the Sales Order. If automatic creation on release is enabled for Sales Orders and the document policy allows it, open the resulting requests with **Transport Requests**.
6. To plan remaining eligible quantities manually, choose **Transport** > **Create Transport Request**. Confirm and open the created request.
7. Review the shipper, consignee, load and unload times, route and request lines.
8. If the request is still **Open**, choose **Release** when it is ready for planning.

## Result

Shipper TMS can create several requests from one Sales Order, for example when lines load at different warehouses or require different transportation conditions. Open **Transport Requests** on the Sales Order to review the quantities and pickup points for each request.

The request is ready for planning when its status is **Released**. You can then assign it to a Transport Order from the request, from the Transport Requests list, or from a planning worksheet.

## What to do next

Choose one of these paths:

| Need | Next step |
|---|---|
| Plan a partial delivery | On the Sales Order, choose **Transport Request Planning** and enter **Qty. to Add** for the units that should travel. If the full quantity already has an active request, adjust that plan first. |
| Add the request to a new trip immediately | Open **Transport Requests**, select the request, and choose **Create New Transport Order**. |
| Combine this request with other demand | Use [Transport Request Load Planning](loadmanagement.md) or [Visual Scheduler](visualscheduler.md). |
| Plan by own-fleet truck slot | Use [Truck Load Management](truckloadmanagement.md). |
| Select an external carrier later | Create or open the Transport Order, then use [Carrier Selection](carrierselection.md). |

## Troubleshooting

| Problem | What to check |
|---|---|
| **Create Transport Request** is unavailable | Check that the Sales Order is **Released**, its **Transport Request Policy** allows manual creation and you have TMS access. |
| No request is created | Check item lines, remaining quantities, endpoint setup, and whether the quantities were already assigned to another Transport Request. |
| A line without Location Code fails | Company Information default Map Location. |
| A drop shipment line fails | The Sales Line must be linked to the related Purchase Order line. |
| The request cannot be released | Fill **Load Date And Time** and **Unload Date And Time** on the Transport Request. |
| The request has a blank or unexpected route | Check **Route No.** on the Sales Order. The order can carry a manual value or a blank even when the customer has a default route. |

## Related

- [Source Documents](source-documents.md)
- [Transport Request](transportrequest.md)
- [Transport Order](transportorder.md)
- [Transport Request Load Planning](loadmanagement.md)
