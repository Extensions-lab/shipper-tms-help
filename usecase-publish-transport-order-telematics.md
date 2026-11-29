---
title: "Use Case: Publish a Transport Order to Telematics"
description: "Send a Transport Order dispatch to a connected telematics provider."
---

# Use case: Publish a Transport Order to telematics

## Goal

Publish a Transport Order to Geotab, Samsara, or Webfleet for execution by a connected fleet platform.

![Publish Transport Order to telematics use case](resources/usecases/screenshot-usecase-publish-telematics.png)

## When to use it

Use this flow when the carrier or fleet execution process is managed in a telematics provider.

## Before you start

- Telematics setup is enabled for the provider.
- The carrier is linked to the telematics setup.
- Vehicle and driver mappings exist when required.
- The Transport Order has complete route stops and schedule data.

## Steps

1. Open the Transport Order.
2. Confirm carrier, vehicle, driver, route stops, and dates.
3. Choose **Publish to Telematics**.
4. Open **Telematics Dispatches**.
5. Review publication status, external dispatch ID, external status, and last result.
6. After a provider changes the stop sequence, choose **Refresh from Telematics** to preview it. You can apply a new order for the same set of stops. To update driver assignments, positions, trips, or routes, choose **Sync Execution Facts**.

## Expected result

- A telematics dispatch record is created or updated.
- Provider-side route or dispatch data is created.
- Available, enabled streams refresh the provider records for this telematics setup.

## What to do next

Monitor the dispatch and telematics logs. For a delivery signature or photo submitted by your delivery integration, open **Execution Entries** on the Transport Order.

## Common errors

| Problem | What to check |
|---|---|
| Publish fails | Provider credentials, carrier setup, vehicle mapping, driver mapping, and route data |
| External status is missing | Provider response, logs, and dispatch refresh |
| Trips or positions do not appear | Check the sync result for the setup, the enabled streams, and whether the provider returned data for the vehicle. |

## Related

- [Telematics dispatch](telematics-dispatch.md)
- [Telematics setup](telematics-setup.md)
- [Execution Entries](execution-entries.md)
