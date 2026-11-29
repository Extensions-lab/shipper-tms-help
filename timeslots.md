---
title: "Time Slots and Delivery Schedules"
description: "Use Time Slot Profiles and Delivery Schedules to calculate planned load and unload dates and times automatically."
---

# Time slots and delivery schedules

Use this setup when your company wants Shipper TMS to calculate planned transportation timing automatically.

The setup has two parts:

- **Delivery Schedule** decides the date
- **Time Slot Profile** decides the time window on that date

![Transport Request timeline with load and unload time slots](resources/transportrequest/tr8.png)

## How to work with these pages

Use these pages together.

1. Create the **Time Slot Profile** first.
2. Add time-slot lines for the real receiving or loading windows.
3. Use **Day of Week** when a time window applies only on specific days.
4. Use an "any day" style slot only when the same time works every day.
5. Create the **Delivery Schedule** that calculates the date.
6. Assign the delivery schedule and time-slot profile to the customer, vendor, location, ship-to address, or order address.
7. Create a test Transport Request and confirm that load/unload date and time values are calculated as expected.

## Create a Time Slot Profile

1. Search for **Time Slot Profiles**.
2. Choose **New**.
3. Fill in **Code** and **Description**.
4. Open the profile lines.
5. Add one or more time slots with:
   - **No.**
   - **Description**
   - **Time Start**
   - **Time End**
   - **Day of Week**

Time slots in the same profile must not overlap on a common day. An **Any Day** slot is checked against every day-specific slot; Monday and Tuesday can use the same hours.

Adjacent windows are allowed: **08:00–12:00** and **12:00–16:00** do not overlap. The end of the first window is the boundary where the next window starts.

Each window must end later than it starts on the same day. A blank **Time Start** means midnight; a blank **Time End** means **23:59:59**. A window cannot have zero duration or continue past midnight. The complete line is checked when you save it, including changes to its day or profile.

An upgrade preserves existing time windows. If an older profile contains overlapping windows, adjust their times or weekdays before saving the affected lines.

## Create a Delivery Schedule

1. Search for **Delivery Schedules**.
2. Choose **New**.
3. Fill in:
   - **Base Date**
   - **Second Base Date**
   - **Base Date Mandatory**
   - **Lead Time**
   - **Calendar**

**Lead Time** adds calendar days to the selected base date. If a **Calendar** is assigned, Shipper TMS then looks for the first working day on or after that date, checking up to 100 consecutive calendar days including the starting date. A working day on the last checked date is accepted.

If no working day is found in that period, the operation stops with an error identifying the calendar and the checked dates. Review the calendar's nonworking days and any customized calendar changes, then retry. Existing Transport Requests are not automatically recalculated when the calendar is corrected.

## Assign the setup to master data

Apply the schedule and time-slot profile on the relevant:

- customer,
- vendor,
- location,
- ship-to address,
- order address.

On a **Location Card**, changing or clearing the **Time Slot Profile** clears the **Default Time Slot**. Select a slot from the new profile, or leave the default blank. This also applies when both profiles contain the same slot code, because their time windows can differ. Keeping the same profile preserves the selected default.

Transfer Orders copy the location's current profile and default slot when you select the transfer-from or transfer-to location. Changing the setup on the Location Card does not update values already copied to existing documents.

On a Sales Return Order, the customer's profile supplies the pickup slots. Open **Transportation > Planning** and choose **Time Slot** to select one for the return. The field is available when the document has a time slot profile.

When upgrading from an earlier version, Shipper TMS clears nonblank location defaults that have no profile or whose slot does not exist in the assigned profile. Valid profile/slot pairs and existing document values are preserved.

## How the system chooses the final time

For each planned load or unload date, Shipper TMS uses the corresponding profile to choose a start time in this order.

1. Use the earliest **Time Start** for that day of the week.
2. If the profile has no slot for that weekday, use the slot selected for that end of the trip, if it exists in the profile.
3. If there is no such selection, use the earliest **Any Day** slot in the profile.

## Example

If a customer accepts deliveries only on Monday and Thursday:

- the delivery schedule can use a calendar that allows only those days,
- the time-slot profile can define separate Monday and Thursday windows,
- newly created Transport Requests will follow that pattern automatically.

## Related

- [TMS Setup](setup.md)
- [Transport Request](transportrequest.md)
- [Truck Load Management](truckloadmanagement.md)
