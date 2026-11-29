---
title: "Execution Entries"
description: "Review transport execution statuses, proof-of-delivery data, pictures, and attachments."
---

# Execution Entries

Use **Execution Entries** to review status events and proof-of-delivery facts for a Transport Order.

Delivery integrations can record an event against a live Transport Order line and attach evidence. To investigate provider positions, trips, or route changes, open the corresponding telematics records. [Telematics sync and logs](telematics-sync-and-logs.md)

![Execution Entries page](resources/execution-entries/screenshot-execution-entries.png)

## What an entry can show

The **Execution Entries** list shows **Type**, **Status Code**, **Description**, and the number of **Attachments**. A **PoD** or **Incident** entry can have a blank status code. The **Images** FactBox shows evidence for the selected entry.

## Open execution entries

1. Open a [Transport Order](transportorder.md) or [Posted Transport Order](posted-transport-orders.md).
2. Choose **Execution Entries**.
3. Review the event list.
4. Open attachments or pictures when available.

Expected result:

- The page shows recorded execution events for the selected transport document.
- Attachments and pictures can be opened when the event includes proof or supporting files.
- Posted orders keep execution history for later customer-service and audit review.

## Attachments and pictures

Use attachments for evidence such as:

- proof-of-delivery image,
- signed document,
- damage photo,
- delivery note scan.

To review or save an attachment:

1. Choose the number in the **Attachments** column to open the attachment list.
2. Select the file and choose **Download** to save a copy to your device.
3. For a PDF, choose **View PDF** to read the document inside Business Central. You can also select its file name to open it; selecting another file type downloads it.

In the **Images** FactBox, use **Next** and **Previous** when the event has multiple attachments. **Export** downloads the selected attachment, and **View PDF** opens a selected PDF. File actions are available when the selected attachment contains a file.

These viewing and downloading actions are available from both live and posted Transport Orders.

Integration accounts can also use the API attachment endpoints to upload or download execution-entry attachments. See [API](api.md).

![Execution Entry with attachment](resources/execution-entries/screenshot-execution-entry-with-attachment.png)

## Attachment rules for integrations

When attachments are uploaded through the API:

- allowed file types are JPEG, PNG, GIF, and PDF;
- file content must be sent as base64;
- the decoded file size must be 10 MB or less;
- the MIME type must match the actual file signature.

For the full API contract, see [Attachment upload rules](api.md#attachment-upload-rules).

## Proof-of-delivery scenario

Use this flow when the driver or integration captures delivery confirmation before posting.

1. The Transport Order is moved to **In Progress**.
2. A delivery status is recorded for the relevant stop or request.
3. The integration records the entry for the Transport Order line, with a description and optional status code and coordinates.
4. A signature, photo, or document scan is attached as an execution entry attachment.
5. The dispatcher reviews the entry before posting the Transport Order.
6. After posting, the posted order keeps the execution history for audit and customer-service review.

An integration can also record a separate PoD or Incident event. For every event type, including Status, an omitted or empty `statusCode` saves the event without changing the stop's current execution status or profile. For example, a new PoD event describing a signed delivery note preserves an existing Delivered status when no new code is supplied.

A nonempty `statusCode` requests a status update together with the new event. The code must belong to the stop's existing execution profile. An invalid code or a missing or deleted profile rejects the whole request, so neither the event nor a status change is saved. Uploading a file to an existing event leaves the stop's status unchanged. See [Create an execution entry](api.md#create-an-execution-entry) for the POST contract.

## Status setup

Execution statuses use the status model selected in **Transport Execution Status Profile** in [TMS Setup](setup.md).

The profile is assigned when a Transport Order line is created. Creating an execution entry preserves that line's profile; changing the Setup default does not switch an existing stop to the new profile through this API.

For status setup, see [Statuses and Status Profiles](statuses.md).

## Good to know

- Execution entries help dispatchers answer "what happened?" after a delivery event.
- Telematics providers may update execution facts when the provider supports the data.
- Attachments should not contain unnecessary personal data.

## Troubleshooting

| Problem | What to check |
|---|---|
| No entries are shown | Confirm that the delivery integration recorded an event for a line on this Transport Order. |
| Attachments are missing | Check whether the event was created with an attachment and whether the integration user has permission to attachment data. |
| Status values are not what users expect | Review the stop's execution profile and its statuses. The **Transport Execution Status Profile** in TMS Setup supplies the default for new lines. |
| Provider events are missing | Check **Telematics Events**, the inbound message status, and the sync results for the carrier's setup. |

## Related

- [Transport Order](transportorder.md)
- [Posted Transport Orders](posted-transport-orders.md)
- [Telematics](telematics.md)
- [Statuses and Status Profiles](statuses.md)
- [API](api.md)
