---
title: "Use Case: Create Warehouse Documents from a Transport Order"
description: "Create warehouse shipments or receipts from a Released Transport Order."
---

# Use case: Create warehouse documents from a Transport Order

## Goal

Create or open warehouse shipments and receipts that are linked to a Transport Order.

![Warehouse document use case](resources/usecases/screenshot-usecase-warehouse-documents.png)

## When to use it

Use this flow when warehouse work should be driven by the transport plan.

## Before you start

- The Transport Order is **Released**.
- The order contains Transport Requests.
- Source lines are supported for warehouse creation.
- Business Central warehouse setup requires shipment or receive handling for the location.

## Steps

1. Before creating the first documents, check **Warehouse Shipment Grouping** and **Warehouse Receipt Grouping** in **Shipper TMS Setup**. Choose **By Transport Request** for separate work by request or **By Transport Order and Location** to combine eligible quantities for the trip at each warehouse. You can use a different setting for each direction.
2. On the **Released** Transport Order, choose **Create Warehouse Documents**. Confirm when prompted.
3. Use **Warehouse Shipments** or **Warehouse Receipts** to open the work, then process it in Business Central.
4. After warehouse posting, choose **Posted Warehouse Shipments** or **Posted Warehouse Receipts** on the Transport Order to review what the warehouse handled.

## Expected result

- Warehouses that require shipment handling receive Warehouse Shipments for eligible Sales Orders, Purchase Return Orders and outbound transfers.
- Warehouses that require receipt handling receive Warehouse Receipts for eligible Purchase Orders, Sales Return Orders and transfers already in transit.
- Open warehouse lines already covering the source quantity count towards the limit, including documents created directly from the source order.
- For a transfer, run the action again after each partial shipment posts. The new receipt covers only the eligible quantity still in transit that needs warehouse handling at the destination.

## What to do next

Pick, ship, receive, or post the warehouse documents according to your warehouse process.

## Common errors

| Problem | What to check |
|---|---|
| Action is unavailable | Transport Order must be **Released** |
| No warehouse document is created | Supported source line, location handling setup, and outstanding warehouse quantity |
| A transfer with an in-transit location produced a shipment only | Post the transfer shipment. The destination must require receipt handling and the trip must have available quantity in transit. |
| Running the action again opens an existing document | Linked warehouse work already exists. TMS creates another document only when the trip has additional transfer quantity available for a warehouse receipt. |

## Related

- [Warehouse Documents](warehouse-documents.md)
- [Transport Order](transportorder.md)
- [Source Documents](source-documents.md)
