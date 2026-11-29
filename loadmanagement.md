---
title: "Transport Request Load Planning"
description: "Use Transport Request Load Planning to assign released Transport Requests to Transport Orders or compartments in a request-first planning worksheet."
---

# Transport Request Load Planning

Use **Transport Request Load Planning** when your planner wants to start with a pool of released requests and assign them into Transport Orders.

This is the request-first planning page in Shipper TMS.

![Transport Request Load Planning worksheet with request pool and planning tree](resources/loadmanagement/load-management.png)

## When to use it

Transport Request Load Planning is best when:

- you plan from the request pool first,
- you want to assign many released requests quickly,
- you work with compartments,
- you want to move requests between Transport Orders in one worksheet.

Use Truck Load Management instead when the planner starts from a specific vehicle, date, and time slot.

Use [Customer Stop Pre-Planner](customerstoppreplanning.md) when the trip already exists and the dispatcher needs to review or adjust the sequence at customer-stop level.

## Which planning tool should I use?

| Planner question | Best tool |
|---|---|
| Which released requests should travel together? | **Transport Request Load Planning** |
| What should this truck carry in this slot? | [Truck Load Management](truckloadmanagement.md) |
| Is this driver available and conflict-free? | [Driver Load Management](driverloadmanagement.md) |
| Where does this work fit on a timeline? | [Visual Scheduler](visualscheduler.md) |

## Before you start

- Transport Requests must be **Released**.
- [TMS Setup](setup.md) must have Transport Request and Transport Order number series.
- Create vehicles, carriers, routes, and compartments first if your planning process depends on them.
- Set the planning period so the request pool and the planning tree show the same operating window.

## How the page is organized

The page has two working areas:

| Area | Purpose |
|---|---|
| **Pending Transport Requests** | Released requests that still need to be assigned |
| **Transport Order Planning** | Existing Transport Orders, compartments, and assigned requests |

## Set the planning period

Use:

- **Previous Period**
- **Set Planning Period**
- **Next Period**

The worksheet filters both the request pool and the planning tree to the selected period.

In **Set Planning Period**, **View by** offers **Day**, **Week**, **Month**, **Quarter**, and **Year**. The same selector is used by Visual Scheduler, Truck Load Management, Driver Load Management, and Customer Stop Pre-Planner.

If a previously saved period type is unsupported, the selector opens on the week containing the original start date. Choose **OK** to apply and save the selection, or **Cancel** to keep the previous settings.

## Filter your planning work

Choose **Filters** to select loading and unloading locations, zone/route combinations, delivery schedules, and transport conditions. Choose **OK** to save your personal selections and update both sections.

- **Pending Transport Requests** shows released requests that match the selected criteria and planning period.
- **Transport Order Planning** shows empty orders and orders containing at least one request that matches all selected criteria. The route and zone in the Transport Order header do not determine this match.
- A matching order is shown with all its compartments and assigned requests, including requests outside your filter. Its capacity figures always describe the complete load.
- Orders must still meet the existing planning-period and status rules: **Open** or **Released**.

Selections within one section are alternatives; different sections must match together on the same request. Blank fields accept any value, and sections without selected entries do not restrict the view. Clearing all selections removes these additional restrictions from both sections.

For example, a manager filtering route A and a manager filtering route B both see an empty order. Once it contains only route A requests, it is shown only in the route A view. If it contains requests for both routes, both managers see the entire order. Use **Refresh** to see changes made by another manager.

## How to work in this window

Use this window when you start from the list of unplanned requests.

1. Set the planning period.
2. Review **Pending Transport Requests** in the upper section.
3. Select one or more released requests that must be planned.
4. In **Transport Order Planning**, select the target Transport Order or compartment.
5. Choose **Assign to Selected Transport Order/Compartment**.
   The selected requests are added to the chosen order or compartment.
6. If no suitable Transport Order exists, select the requests and choose **Assign to New Transport Order**.
   Shipper TMS creates a new Open Transport Order and assigns the selected requests.
7. Review the lower tree to confirm where the requests were placed.
8. If the plan does not look right, select another target and reassign the request as needed.
9. Choose **Refresh** after changes made from another page.
10. Choose **Visual Scheduler** when you need to switch from worksheet planning to timeline planning.

After you confirm an assignment, Shipper TMS checks the current transportation condition of the target order again. If another user changed it to an incompatible condition while the confirmation was open, the assignment is rejected. Refresh the plan and choose a compatible target.

Use this page instead of Truck Load Management when the planner thinks "which requests need to be assigned?" rather than "what should this truck carry?"

![Load Management request assignment](resources/loadmanagement/screenshot-load-management-assign-requests.png)

## Main actions

| Action | Use it for |
|---|---|
| **Filters** | Filter pending requests and show empty orders or orders containing at least one matching request |
| **Assign to New Transport Order** | Create a new Transport Order from the selected pending requests |
| **Assign to Selected Transport Order/Compartment** | Add the selected pending requests to the selected Transport Order or compartment |
| **Customer Stop View** | Open Customer Stop Pre-Planner for the selected Transport Order, or for unassigned requests in the current planning period |
| **Refresh** | Rebuild both sections |
| **Visual Scheduler** | Open the scheduler for the same planning period |

## Planning indicators

| Indicator | How to use it |
|---|---|
| Pending request | Request is released and not assigned to a Transport Order |
| Assigned request | Request is already placed under a Transport Order or compartment |
| Compartment node | Vehicle compartment that can receive compatible requests |
| Capacity total | Current weight, volume, footage, or logistic unit usage for the target order |
| Conflict or warning | Planning rule that should be reviewed before release |

## Typical workflow

1. Open **Transport Request Load Planning**.
2. Set the planning period.
3. In the upper section, select the released requests that need a truck.
4. In the lower section, select an existing Transport Order or compartment.
5. Choose **Assign to Selected Transport Order/Compartment**.
6. If you need a new order, choose **Assign to New Transport Order** instead.
7. Review the lower planning tree and move work as needed.

## Good to know

- This page works with **Released** requests.
- The lower tree can show compartment-based planning when the vehicle configuration supports it.
- Use **Customer Stop View** when the dispatcher wants to see the same planning period grouped by customer stop before or after requests are assigned.
- Use this page when you think in documents first.
- Use [Truck Load Management](truckloadmanagement.md) when you think in truck slots first.

## Troubleshooting

| Problem | What to check |
|---|---|
| A request is missing from the upper list | Confirm the request is **Released**, inside the planning period, not already assigned, and matches your **Filters** selections. |
| A Transport Order is missing from the lower tree | Check its status and planning period. With active **Filters**, a non-empty order must contain at least one request matching all selected criteria. |
| **Assign to Selected Transport Order/Compartment** does not do what you expect | Select both the pending request and a valid target order or compartment. |
| The target order cannot be changed | The target Transport Order must be **Open** for planning changes. |
| Capacity looks wrong | Review item weights/volumes, logistic unit estimates, vehicle capacity, and compartment setup. |
| The page looks stale after changes elsewhere | Choose **Refresh**. |

## Related

- [Truck Load Management](truckloadmanagement.md)
- [Driver Load Management](driverloadmanagement.md)
- [Visual Scheduler](visualscheduler.md)
- [Transport Request](transportrequest.md)
- [Transport Order](transportorder.md)
