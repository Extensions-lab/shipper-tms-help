---
title: "API"
description: "Use Shipper TMS API pages for integrations with carriers, vehicles, transport orders, execution entries, telematics, and attachments."
---

# API

Shipper TMS exposes Business Central API pages for integrations that need transport data without using the Business Central user interface.

Use the API for:

- carrier, driver, vehicle, map location, and logistic unit master data,
- Transport Order and Transport Request line integrations,
- delivery execution facts and attachments,
- telematics setup, webhooks, and administration actions.

![API integration overview](resources/api/screenshot-api-overview.png)

## API identity

| Setting | Value |
|---|---|
| Publisher | `extensionslab` |
| API group | `stms` |
| Version | `v1.0` |

Business Central API URLs use this pattern:

```http
https://api.businesscentral.dynamics.com/v2.0/{environment}/api/extensionslab/stms/v1.0/companies({companyId})/{entitySet}
```

Use the standard Business Central OAuth 2.0 and Microsoft Entra ID model for authentication. Create a dedicated integration account or app registration and assign only the Shipper TMS permission sets required for the integration.

## Endpoint table

| API page | Entity name | Entity set | Use |
|---|---|---|---|
| TMAS API Carrier | `carrier` | `carriers` | Carrier master data |
| TMAS API Driver | `driver` | `drivers` | Driver master data |
| TMAS API Vehicle | `vehicle` | `vehicles` | Vehicle master data |
| TMAS API MAP Location | `maplocation` | `maplocations` | Map locations and coordinates |
| TMAS API Logistic Unit | `logisticunit` | `logisticunits` | Logistic unit headers |
| TMAS API Logistic Unit Line | `logisticunitline` | `logisticunitlines` | Logistic unit line data |
| TMAS API Transport Order | `transportorder` | `transportorders` | Transport Order headers |
| TMAS API Transport Order Line | `transportorderline` | `transportorderlines` | Transport Order lines and route details |
| TMAS API TR Line | `transportrequestline` | `transportrequestlines` | Transport Request line data |
| TMAS API Execution Entry | `executionentry` | `executionentries` | Delivery and execution facts |
| TMAS API Exec. Entry Attch. | `executionentryattachment` | `executionentryattachments` | Execution-entry attachment metadata and file content |
| TMAS API Telematics Setup | `telematicsSetup` | `telematicsSetups` | Telematics setup and webhook ingress |
| TMAS API Telematics Admin | `telematicsAdmin` | `telematicsAdmins` | Provider administration actions |

When reading `carriers`, the values of `defaultVehicleName`, `defaultDriverName`, and `defaultUnitTypeDescription` come from the current linked records. For `drivers`, the same rule applies to `carrierName` and `defaultVehicleName`. These read-only fields return an empty string when the corresponding number or code is blank or the linked record is missing.

## Logistic unit line ownership

When updating `logisticunitlines`, `unitSystemID` must match the `id` of the logistic unit identified by the line's `unitNo`. Omit `unitSystemID` to retain a correct existing link, or send the same correct GUID. A different or all-zero GUID rejects the entire update, including any other fields in the request.

The API does not allow changing `unitNo` or `lineNo` on an existing line. Changing `unitSystemID` cannot be used to move cargo to another logistic unit. Normal line creation continues to derive the parent GUID from `unitNo`.

An existing inconsistent link must be corrected to the actual owner's GUID before other updates can succeed, or in the same request; the usual Logistic Units validation rules still apply. Updates do not automatically repair old links.

## Transport Request line units and weights

For a Transport Request line linked to an existing source document line, `unitofMeasureCode` and its quantity-per-unit factor must match that source line. Saving a different unit is rejected, even when it represents an available quantity in base units. For example, a request sourced from a PCS sales line cannot be saved in BOX. Set the required unit on the source document and use the normal source reconciliation/request creation process.

Use `qtytoTransport` to change the selected quantity in the source unit; `quantity` is the informational source quantity. The source-quantity limit still applies. Initial creation retains the source document's stored unit factor, weights and quantities, including historical values on posted sources. The current item-unit setup does not replace the factor saved on that document.

Existing mismatches are not converted automatically. They must be resolved before saving the line, releasing the request or Transport Order, assigning the request, or creating warehouse documents for that line. Recreate the affected request line from its source and verify its allocation. Posted transport history is unchanged. Lines without an available supported source retain their existing fallback behavior; this rule does not restrict weight, length or volume units.

## AL distance API

AL extensions can use codeunit **TMAS Geolocation API**:

- `GetDistanceInMeters` returns a **Decimal distance in metres** and a duration. Overloads accept MAP Location codes or records, with an explicit mode of transport or the configured default.
- Existing `GetDistance` overloads retain their **Integer distance in the current base distance unit** contract. These values are rounded and are intended for compatibility, not precise pricing.
- A nonempty returned error text means that the route could not be resolved. A successful zero-length route is valid; do not use a zero distance alone as an error indicator.

The metre API uses the precise route cache, accepts manual distances, and refreshes older calculated data when needed. This is an AL codeunit API, not an additional HTTP endpoint or a change to the API-page version.

## Permission sets

| Integration type | Permission set caption | Permission set name |
|---|---|---|
| General Shipper TMS API integration | Shipper TMS - API | `Shipper TMS API` |
| Telematics webhook or data integration | Shipper TMS - Tel. API | `TMAS Telematics API` |
| Telematics administration integration | Shipper TMS - Tel. Admin API | `TMAS Tel. Admin API` |

For user-facing setup, see [Assign Permission Sets](assignpermissionsets.md).

## Example requests

### List Transport Orders

```http
GET /api/extensionslab/stms/v1.0/companies({companyId})/transportorders?$select=id,no,status,carrierNo,driverNo,vehicleNo,totalDistance
Authorization: Bearer {token}
Accept: application/json
```

### Filter Transport Orders by status

```http
GET /api/extensionslab/stms/v1.0/companies({companyId})/transportorders?$filter=status eq 'Open'
Authorization: Bearer {token}
Accept: application/json
```

### Update a vehicle assignment

```http
PATCH /api/extensionslab/stms/v1.0/companies({companyId})/transportorders({id})
Authorization: Bearer {token}
If-Match: *
Content-Type: application/json

{
  "vehicleNo": "TRUCK-01",
  "driverNo": "DRIVER-01"
}
```

### Create a map location

```http
POST /api/extensionslab/stms/v1.0/companies({companyId})/maplocations
Authorization: Bearer {token}
Content-Type: application/json

{
  "no": "CUST-ATL-01",
  "description": "Atlanta customer dock",
  "address": "100 Main St",
  "city": "Atlanta",
  "postCode": "30301",
  "countryRegionCode": "US",
  "latitude": 33.7490,
  "longitude": -84.3880
}
```

Field names follow the API page field names from the extension. Confirm names in your Business Central `$metadata` endpoint before building a production connector.

## Delete a route line

`DELETE /transportorderlines({id})` is allowed only while the Transport Order is **Open**. Deleting a request's loading or unloading line also removes its matching route line and returns the Transport Request to **Released**, ready for planning again.

For **Released** and **In Progress** orders, deletion is rejected and the route and request assignment remain unchanged. This restriction also applies to additional service stops that have no Transport Request. Reopen the order through the allowed status transitions before changing its route.

## Create an execution entry

Use `POST /executionentries` to record an event for an existing live Transport Order line. Supply `documentNo` and `documentLineNo` to identify the line. The event type can be `Status`, `PoD`, or `Incident`; omitting `type` uses `Status`.

The same `statusCode` rules apply to every event type, including `Status`:

| `statusCode` in the request | Result |
|---|---|
| Omitted or an empty string | Saves the event and preserves the line's current execution status and profile. An empty value does not clear the current status. |
| Nonempty code in the line's existing execution profile | Saves the event and updates the line's current execution status together. The profile stays unchanged. |
| Unknown code, or a code that exists only in another profile | Rejects the entire POST with a validation error. No event or status change is saved. |

A nonempty code also requires the line to have an existing execution profile. If that profile is blank or has been deleted, the POST fails with a validation error. The API does not replace the line's profile with the current **Transport Execution Status Profile** from TMS Setup.

For example, this request records delivery evidence while preserving the stop's current status:

```json
{
  "documentNo": "TO-001",
  "documentLineNo": 10000,
  "type": "PoD",
  "description": "Signed delivery note received"
}
```

To record the same event and set the delivery status, include `"statusCode": "DELIVERED"`, provided `DELIVERED` exists in that line's execution profile. A later attachment upload is a separate request; its failure does not undo an already saved event or status update.

## Execution entry attachments

The **Shipper TMS - API** permission set supports reading, creating, updating, and deleting execution-entry attachments through this API, including uploading content to an existing attachment. The API page supplies the required table permissions for these operations. The account still needs the applicable license and platform/media permissions.

The execution-entry attachment API supports service actions for:

- `DownloadAttachment`
- `UploadAttachment(base64content, Description1, MimeType1)`

Use these actions for proof-of-delivery photos, signed documents, or delivery evidence that must be attached to an execution entry.

The `executionEntryNo` attachment field contains the parent execution entry's GUID (`executionentries.id`), rather than its numeric entry number. Supply this GUID when creating an attachment. Reading an attachment returns the GUID of its stored parent, including for posted Transport Orders.

The parent is fixed after creation. Omit `executionEntryNo` when updating an attachment, or send the same parent GUID; changing or clearing it is rejected. If the parent execution entry no longer exists, reading the attachment returns `00000000-0000-0000-0000-000000000000` in this field so that the remaining attachments can still be read.

## Attachment upload rules

Execution entry attachments accept only these MIME types:

- `image/jpeg`
- `image/png`
- `image/gif`
- `application/pdf`

Send file content as base64. The maximum decoded file size is **10 MB**.

The API validates the file signature against the MIME type, so the MIME type must match the actual file content. For JPG/JPEG files, use `image/jpeg`; `image/jpg` is accepted and normalized to `image/jpeg`.

![Attachment upload API example](resources/api/screenshot-api-attachment-upload-postman.png)

Example upload action body:

```json
{
  "base64content": "JVBERi0xLjQK...",
  "Description1": "Signed delivery note",
  "MimeType1": "application/pdf"
}
```

## Telematics API actions

The telematics setup API supports webhook ingress:

| Entity set | Action | Use |
|---|---|---|
| `telematicsSetups` | `ReceiveWebhook(RequestUri, HeadersJson, PayloadText)` | Receive provider webhook payloads |

The telematics admin API supports provider administration:

| Entity set | Action | Use |
|---|---|---|
| `telematicsAdmins` | `RegisterSamsaraRouteWebhook` | Register Samsara route webhook for the selected setup |
| `telematicsAdmins` | `DeleteSamsaraRouteWebhook` | Delete Samsara route webhook for the selected setup |
| `telematicsAdmins` | `EnsureWebfleetRouteQueue` | Ensure Webfleet route queue exists |
| `telematicsAdmins` | `DeleteWebfleetRouteQueue` | Delete Webfleet route queue |
| `telematicsAdmins` | `GetRouteIngressContract` | Return the expected route-ingress contract |

Treat telematics admin actions as privileged operations. Do not expose them to broad integration accounts.

## Error handling

| Error | Common cause | What to do |
|---|---|---|
| 401 Unauthorized | Missing or expired OAuth token | Refresh the token and verify the app registration |
| 403 Forbidden | Permission set missing | Assign the required Shipper TMS API permission set |
| 404 Not Found | Wrong company, environment, entity set, or record id | Verify the URL and company id |
| 409 Conflict | Record was changed by another user or process | Re-read the record and retry with the current ETag |
| 422 or validation error | Business Central validation failed | Read the error detail and fix required fields, status, or setup |
| 500 Provider error | External telematics or map provider failed | Check Shipper TMS logs and provider credentials |

## Versioning

The current API version is `v1.0`. Treat entity set names and service action contracts as integration contracts for this version. Recheck `$metadata` after installing a new Shipper TMS app version, especially before changing telematics or attachment integrations.

## Security guidance

- Use a dedicated service account or app registration.
- Assign only the required Shipper TMS API permission sets.
- Store client secrets, certificates, API keys, and provider tokens in an approved secret store.
- Do not reuse personal user accounts for integrations.
- Do not capture OAuth tokens, provider keys, or telematics secrets in screenshots.
- Log integration errors outside the production UI where support teams can review them.

## Related

- [Assign Permission Sets](assignpermissionsets.md)
- [Telematics](telematics.md)
- [Telematics setup](telematics-setup.md)
- [Execution Entries](execution-entries.md)
- [Transport Order](transportorder.md)
