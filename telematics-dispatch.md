---
title: "Telematics Dispatch"
description: "Publish, cancel, refresh, and review Transport Order dispatches sent to a telematics provider."
---

# Telematics Dispatch

Use telematics dispatch when a Transport Order should be sent to the provider as a route, job, or dispatch.

## Before you start

- The carrier has a telematics setup code.
- The telematics setup is enabled and has valid credentials.
- The Transport Order has route stops.
- Vehicle and driver mappings exist when the provider requires them.
- Dates, times, and addresses are complete enough for provider dispatch.

## Publish a Transport Order

1. Open the [Transport Order](transportorder.md).
2. Confirm the carrier, vehicle, driver, and route stops.
3. Choose **Publish to Telematics**.
4. Review the confirmation or provider result.
5. Open **Telematics Dispatches** to review the provider status.

Expected result:

- A telematics dispatch record is created or updated.
- The record stores provider, setup code, external dispatch ID, external status, vehicle and driver external IDs, stop count, and publish result.
- Provider-side route or dispatch data is available according to the provider's rules.

For Samsara, the route is assigned to the selected driver. If no driver is selected, it is assigned to the vehicle. A vehicle mapping is required in both cases; a selected driver must also have a mapping. The dispatch record keeps both vehicle and driver details even when the route is assigned only to the driver.

Each published Samsara route and stop has its own integration identifier, including repeated visits to the same waypoint. Previously published routes remain readable after an extension update; the update does not republish or rewrite them.

![Telematics dispatch log](resources/telematics/screenshot-telematics-dispatch-log.png)

## Cancel or refresh a dispatch

| Action | Use it when | Result |
|---|---|---|
| **Cancel Telematics Dispatch** | The dispatch should no longer be active in the provider | Sends a cancel request and updates the dispatch status |
| **Refresh from Telematics** | The published route may have changed | Reads the provider route and offers to apply a compatible change in stop order |
| **Sync Execution Facts** | You need updated driver assignments, positions, trips, or routes | Runs the supported, enabled streams for this telematics setup and reports which streams ran or were skipped |
| **Show Location** | Dispatcher needs current vehicle position | Opens current mapped vehicle location when available |

**Refresh from Telematics** can reorder existing route stops only when the local and provider routes contain the same stop identities and number of groups. If stops were added, removed, replaced, or cannot be matched, the preview explains the difference and does not offer automatic apply. It does not add or delete transport requests.

If local stops are added, removed, or reordered, or their waypoints change after the preview, applying that preview is rejected. Run **Refresh from Telematics** again to review the current route before applying changes.

## Dispatch statuses and review fields

| Field | What it tells you |
|---|---|
| **Publication Status** | Local dispatch publication state |
| **External Dispatch ID** | Provider-side identifier |
| **External Status** | Latest provider-side status known to Shipper TMS |
| **Vehicle External ID** | Provider vehicle used for the dispatch |
| **Driver External ID** | Provider driver used for the dispatch |
| **Published At** | When publication succeeded |
| **Last Attempt At** | Last publish, refresh, or cancel attempt |
| **Last Result** | Latest provider result message |
| **Last Error Message** | Latest error text |
| **Reconciliation Needed** | Remote action succeeded but local projection still needs cleanup |

## Related

- [Telematics setup](telematics-setup.md)
- [Telematics provider mapping](telematics-provider-mapping.md)
- [Telematics sync and logs](telematics-sync-and-logs.md)
- [Transport Order](transportorder.md)
