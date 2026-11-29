---
title: "Use Case: Create Your First Transport Order"
description: "Create a new Transport Order from released Transport Requests in Shipper TMS."
---

# Use case: Create your first Transport Order

## Scenario

You already have one or more **Released Transport Requests** and now want to create the actual trip document.

Use this process when the planner knows that the selected requests should travel together.

![First Transport Order use case](resources/usecases/screenshot-usecase-first-transport-order.png)

## Before you start

- At least one Transport Request must be **Released**.
- Requests that should go on this trip should not already be assigned to another Transport Order.
- [TMS Setup](setup.md) must have **Transport Order Nos.** and **Default Mode of Transport** filled.
- Carriers, vehicles, drivers, and map provider setup should be ready if your process uses them.

## Steps

1. Open **Transport Requests**.
2. Filter the list to the requests you want to plan.
3. Select the released requests.
4. Choose **Create New Transport Order**.
5. Open the created order when prompted.
   The selected requests are added to the new order.
6. On the order, review:
   - carrier,
   - vehicle,
   - driver,
   - route stops,
   - calculated totals.
7. Use **Get Transport Time & Distance** if you want route metrics.
   The distance and duration fields update when the map provider returns a result.
8. Use **Carrier Selection** if an external carrier should be chosen by rate.
9. Review transport charges if carrier selection or manual cost entry created charge lines.
10. Release the order when planning is complete.
    The status changes to **Released**.
11. If warehouse work is required, choose **Create Warehouse Documents**.
12. Print the required transport documents.
13. Choose **In Progress** when the trip starts.
14. Post the order after execution and posting prerequisites are complete.

## Alternative: create one order per route

On **Transport Requests**, select the requests to plan and choose **Create Transport Orders by Route**. Review the count for each route before confirming. Only unassigned **Released** requests with a **Route No.** count towards the new orders. The message lists skipped requests separately.

The command creates one Transport Order for each distinct Route No. and copies that route to the order. Requests with the same route stay together even when their geographic zones differ. A common zone is copied only when all requests in that route group have the same nonblank zone.

For example, if three unassigned Released requests have routes NORTH, SOUTH, and a blank route, the action creates two orders. The third request stays Released and available for planning.

## Status path

Use this sequence for the first test:

```text
Transport Request: Released
    |
    v
Transport Order: Open
    |
    v
Transport Order: Released
    |
    v
Transport Order: In Progress
    |
    v
Posted Transport Order
```

Keep the Transport Order **Open** while you are changing carrier, vehicle, driver, route, requests, or charges.

## Result

A new Transport Order is created and the selected requests are linked to it.

After release, the order is ready for warehouse document creation, printing, telematics dispatch, and execution.

After posting, the live order is moved to [Posted Transport Orders](posted-transport-orders.md).

## Troubleshooting

| Problem | What to check |
|---|---|
| **Create New Transport Order** creates nothing | Select requests with status **Released**. Open or already assigned requests are skipped. |
| **Create Transport Orders by Route** creates nothing | Select at least one unassigned **Released** request with **Route No.** filled. |
| A request was skipped because **Route No.** is blank | To plan it later by route, reopen the request, fill **Route No.**, release it, and run the action again. |
| You cannot change the created order | Planning changes require **Open** status. Choose **Reopen** if needed. |
| Distance does not calculate | Check map provider setup, route stop map locations, and mode of transport. |
| Warehouse documents are unavailable | Release the Transport Order first. |
| Posting does not complete | Set the order to **In Progress**, confirm it has lines, and resolve charge-link or source-document posting blockers. |

## Related

- [Transport Request](transportrequest.md)
- [Transport Order](transportorder.md)
- [Transport Request Load Planning](loadmanagement.md)
- [Carrier Selection](carrierselection.md)
- [Warehouse Documents](warehouse-documents.md)
