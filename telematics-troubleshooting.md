---
title: "Telematics Troubleshooting"
description: "Resolve common telematics setup, dispatch, mapping, webhook, and synchronization issues."
---

# Telematics Troubleshooting

Use this page when telematics setup, dispatch publication, webhook processing, or execution synchronization does not behave as expected.

## Common issues

| Problem | What to check |
|---|---|
| Publish action fails | Provider setup is enabled, credentials are valid, carrier has setup code, route stops exist, and vehicle or driver mapping is complete |
| The Role Center Fleet Map has no positions | Check for saved coordinates in **Telematics Vehicle Locations** and run the position sync if needed. For **Show Location** on a specific order, also check the vehicle mapping. [Fleet Map](telematics.md#fleet-map) |
| Dispatch is published to the wrong provider record | Review **Telematics Entity Mapping** for duplicate or stale vehicle and driver mappings |
| Webhook is not received | API URL, OAuth or provider authentication, telematics setup API permission set, and provider webhook registration |
| An inbound message arrived but the expected route or stop update is missing | Open **Telematics Inbound Messages** and check the status and error for that delivery. After correcting the cause, use **Replay Message** on the affected row. [Retry guidance](telematics-sync-and-logs.md#retry-guidance) |
| Sync keeps retrying | Review sync state, last error category, provider rate limits, credentials, and next poll time |
| Admin API action fails | Confirm the selected setup is the right provider, and the account has `TMAS Tel. Admin API` permission |
| Provider secret is visible in a screenshot | Rotate the secret and replace the screenshot with a masked version |

## Provider-specific checks

| Provider | If this fails | Check this first |
|---|---|---|
| **Geotab** | Vehicle, driver, or position sync | Database name, credentials, and whether the service account can see the vehicles in Geotab |
| **Samsara** | Publishing a route fails for a selected driver | Check both the vehicle mapping and the selected driver's mapping for this setup. Samsara assigns the route to that driver. An order without a selected driver uses the mapped vehicle. |
| **Samsara** | Route webhook updates are missing | Check webhook registration, webhook URL, telematics API permission set, and token scope. |
| **Webfleet** | Route publication or queue processing | Route queue setup, account credentials, queue status, and whether the provider route ID is returned |

## Safe retry process

1. Fix the obvious setup or mapping issue first.
2. Retry the smallest affected sync stream or dispatch action.
3. Review the log entry created by the retry.
4. Check the affected provider records, dispatch status, or mappings.
5. Avoid repeated full syncs until the error category is understood.

## Escalation checklist

Collect this information before escalating to support:

- telematics setup code and provider,
- Transport Order number if dispatch-related,
- vehicle and driver numbers,
- provider external IDs,
- latest telematics log entry message,
- latest sync state error category and result message,
- sanitized webhook or provider response sample.

Do not include API keys, passwords, OAuth tokens, or provider secrets in the escalation package.

## Related

- [Telematics overview](telematics-overview.md)
- [Telematics setup](telematics-setup.md)
- [Telematics provider mapping](telematics-provider-mapping.md)
- [Telematics sync and logs](telematics-sync-and-logs.md)
