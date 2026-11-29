---
title: "Telematics"
description: "Connect Shipper TMS to telematics providers such as Geotab, Samsara, and Webfleet."
---

# Telematics

Use **Telematics** when Shipper TMS must exchange route, dispatch, vehicle, driver, position, or execution data with a fleet platform.

Supported provider options include:

- **Geotab**,
- **Samsara**,
- **Webfleet**.

![Telematics Setup card with connection and sync actions](resources/telematics/telematics-setup-card.png)

## Telematics guide

| Topic | Use it for |
|---|---|
| [Telematics overview](telematics-overview.md) | Understand what the telematics subsystem does |
| [Telematics setup](telematics-setup.md) | Create provider setup records, credentials, and sync settings |
| [Telematics provider mapping](telematics-provider-mapping.md) | Map external vehicles, drivers, zones, and locations to Shipper TMS records |
| [Telematics dispatch](telematics-dispatch.md) | Publish, cancel, refresh, and review Transport Order dispatches |
| [Telematics sync and logs](telematics-sync-and-logs.md) | Review sync state, inbound messages, logs, positions, trips, and events |
| [Telematics troubleshooting](telematics-troubleshooting.md) | Resolve common provider, mapping, webhook, and retry issues |

## Transport Order actions

A connected order can expose actions such as:

- **Publish to Telematics**,
- **Cancel Telematics Dispatch**,
- **Refresh from Telematics**,
- **Sync Execution Facts**,
- **Show Location**,
- **Telematics Dispatches**,
- **Telematics Links**.

The exact action result depends on the provider, credentials, mapping, and provider-side configuration.

## Fleet Map

Open **Telematics Fleet Map** from the Dispatcher or Agent Role Center to view all saved vehicle positions available to you in the current company, across its telematics setups. A vehicle does not need an internal mapping to appear; mapping adds the corresponding Shipper TMS vehicle and driver details.

The map shows the last saved positions. Opening it does not run provider synchronization. Check the recorded time in the vehicle details and use the position synchronization actions when you need updated data.

For a narrower view, open **Telematics Vehicle Locations**. **Show on Map** displays the current vehicle. **Show Selected Vehicles on Map** uses the current list filters, so filter the list to the vehicles you want before choosing it.

Fleet Map requires **Google Map** as the map provider in Shipper TMS Setup and a configured Google API key. Positions with both latitude and longitude equal to zero are omitted. If the requested view has no positions with coordinates, a message explains that there is nothing to display.

## Security note

Telematics credentials, API tokens, webhook secrets, and provider payloads can contain sensitive operational data.

- Do not include keys or tokens in screenshots.
- Use secret management for passwords and tokens where available.
- Limit telematics admin API access to trusted integration accounts.

## Related

- [Carriers](carrier.md)
- [Vehicles](vehicle.md)
- [Drivers](driver.md)
- [Transport Order](transportorder.md)
- [Execution Entries](execution-entries.md)
- [API](api.md)
