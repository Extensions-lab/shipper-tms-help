---
title: "Routes"
description: "Use routes to group transportation work by geography and to default resources in Shipper TMS."
---

# Routes

Use **Routes** to group customers, vendors, ship-to addresses, order addresses, and locations into logical transportation corridors.

A route in Shipper TMS is not a turn-by-turn map path. It is a planning label that helps you:

- group demand,
- filter requests,
- default carrier, vehicle, and driver values,
- plan by route in Visual Scheduler.

![Transport route planning concept](resources/transportorder/transportorder2.png)

## How to work in this page

Use the route list when you maintain planning areas or recurring delivery corridors.

1. Add one row per logical route.
2. Use **Code** for a short route identifier that planners recognize.
3. Use **Description** to make the route understandable in filters and planning boards.
4. Set default carrier, vehicle, and driver only when that route normally uses the same resources.
5. Use **Scheduler Sort Order** to place common routes near the top of scheduler views.
6. Use **Block for Scheduling** when the route should not appear as a planning resource.
7. Drill down from **No. of Customers** when you want to review customers assigned to the route.

## Create a route

1. Search for **Routes**.
2. Add a new row.
3. Fill in **Code** and **Description**.
4. If needed, set:
   - **Default Carrier No.**
   - **Default Vehicle No.**
   - **Default Driver No.**
5. Set **Scheduler Sort Order** if you use route-based scheduling.
6. Enable **Block for Scheduling** only if the route should not appear in scheduler views.

## Assign a route to master data

Set **Default Route No.** on:

- **Customer**
- **Vendor**
- **Ship-to Address**
- **Order Address**
- **Location**

You can also set **Route Sequence** on the same records if the stop order usually follows a fixed sequence.

## Limit the routes available to a customer or vendor

On the **Customer Card** or **Vendor Card**, use these two fields together:

| Field | Purpose |
|---|---|
| **Available Routes** | A standard Business Central filter that limits which routes can be selected for the customer or vendor |
| **Default Route No.** | The single route proposed by default for the customer or vendor |

Use the lookup on **Available Routes** to open the full **Routes** list. Choose one route, or use **Select More** to mark several routes, and then choose **Select**. Shipper TMS adds the selected route codes to the current filter and does not add duplicates, including routes already covered by a range or wildcard.

You can also enter or edit the filter manually. For example, use `R1|R2|R7|R8` to allow those four route codes. Because this is a standard Business Central filter, supported operators such as ranges and wildcards are available. Shipper TMS validates the filter syntax immediately when you leave the field and shows an Available Routes-specific error if the expression cannot be applied to Route Code. Leave **Available Routes** blank to allow every existing route. In that case, route lookups show the full **Routes** list.

When **Available Routes** is filled, set **Default Route No.** to a route that matches the filter. Customer route lookups show only matching routes on the Customer Card, Ship-to Address, Sales Order, Sales Return Order, Sales Invoice, Sales Credit Memo, and customer-based Transport Request. Vendor and Order Address default-route lookups use the Vendor filter. Direct entry is checked against the same filter.

Changing **Available Routes** cannot leave an existing Ship-to Address or Order Address with a default route outside its parent Customer or Vendor filter. Clear or change the address default first, or include that route in the filter.

> **Note:** Available Routes is a filter, not a set of linked Customer-Route records. Renaming a route does not update route codes embedded in the filter, and the filter cannot store customer-specific attributes such as sequence, delivery day, or zone for each route.

## How customer route selection works

The customer default follows this path:

```text
Customer Default Route No.
    -> Sales Order Route No.
    -> Transport Request Route No.
```

On a Sales Order, the planner can replace the proposed route with any route allowed by the sell-to customer's **Available Routes** filter. Both lookup selection and direct entry are validated.

If a selected Ship-to Address has its own default route, that route replaces the customer default only when it is allowed for the sell-to customer. The Ship-to Address itself also rejects a default route outside the Customer filter. If the Ship-to Address default is blank, Shipper TMS keeps or restores the customer default instead of clearing the Sales Order route. Order Address defaults follow the same rule using the parent Vendor filter.

On a Transport Request, the route lookup uses the consignee customer first. If the consignee is not a customer, it uses the shipper customer. When neither endpoint is a customer, no customer-specific route filter is applied.

The route can be changed on an **Open**, unassigned Transport Request even when the request already has ordinary request lines. Reopen a **Released** request before changing its route. Remove an **Assigned** request from its Transport Order before changing the route.

## Create Transport Orders by route

Use **Create Transport Orders by Route** on the Transport Requests page to create one Transport Order for every unique Route No. in the selected released requests. Selected requests without a Route No. are skipped and remain unchanged; they do not block orders from being created for the other route groups. The confirmation and completion messages count only requests that have a Route No. and will actually be processed.

## How route defaults are used

Review **Route No.** on the sales, purchase, or transfer document before creating a request. On a Purchase Order, changing the Ship-to destination can change the proposed route. On a Transfer Order, **Transfer Planning Source** determines which warehouse supplies the default. See [purchase zone and route](transportrequest.md#purchase-zone-and-route) and [transfer planning defaults](setup.md#transfer-planning-defaults).

A new Transport Request uses the route saved on its source document. If the route is blank, the request also starts with a blank route. When you plan from a posted document, the request uses the route saved at posting.

On a Transport Order, you can filter **Get Transport Requests** by route. If you set the order's route while its carrier is blank, Shipper TMS can also apply the route's default carrier, vehicle, and driver.

## Related

- [Route Sequence](routesequence.md)
- [Transport Request](transportrequest.md)
- [Transport Order](transportorder.md)
- [Visual Scheduler](visualscheduler.md)
