---
title: "Use Case: Review Delivery Execution and Posted History"
description: "Review execution entries, attachments, and posted Transport Order history after delivery."
---

# Use case: Review delivery execution and posted history

## Goal

Find delivery events, proof-of-delivery evidence, and posted Transport Order history.

![Execution history use case](resources/usecases/screenshot-usecase-execution-history.png)

## When to use it

Use this flow for customer service, audit review, delivery proof, or post-delivery investigation.

## Before you start

- The delivery integration recorded an execution entry for the order. For a proof-of-delivery review, the entry has the relevant attachment.
- The Transport Order is still live or has been posted.
- The user has permission to view execution entries and attachments.

## Steps

1. Open the live Transport Order if you know its number. If you have the source document, such as a Posted Sales Shipment, select **Transportation Documents**. Open the relevant trip if a list appears.
2. If the field shows a current trip and you are investigating an earlier delivery, search for **Posted Transport Orders** and open the earlier order by number. You can also start here when you already know the posted order number.
3. Choose **Execution Entries**.
4. Review the **Type**, **Status Code**, and **Description** of the delivery event. For provider position history, open **Telematics Position Entries** for the vehicle.
5. Choose the number in **Attachments**. Use **View PDF** for a signed PDF or **Download** to save the selected file.
6. Review posted lines, charges, and source document references if the order is posted.

## Expected result

- The user can see what happened during delivery.
- Attachments provide proof or supporting evidence when available.
- Posted history preserves the final route, resources, source links, and charges.

## What to do next

Use the posted order for audit and customer-service questions. Use related sales, purchase, warehouse, or finance documents for corrections.

## Common errors

| Problem | What to check |
|---|---|
| No execution entries appear | Check that the delivery integration recorded an event against a line on the order. Provider trip and position records are available separately in telematics. |
| **Transport Orders** is unavailable on the source document after posting | Use **Transportation Documents** to open the linked posted order, or search for **Posted Transport Orders** by number. |
| Attachment is missing | Attachment upload, permissions, and file type |
| Posted order is read-only | Posted history is intentionally read-only; corrections belong in related finance or source documents |

## Related

- [Execution Entries](execution-entries.md)
- [Posted Transport Orders](posted-transport-orders.md)
- [Telematics sync and logs](telematics-sync-and-logs.md)
