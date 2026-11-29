---
title: "Buy Licenses"
description: "Purchase Shipper TMS licenses and assign them to the users who work with transportation tasks."
---

# Buy licenses

Check which users need direct access to transport features before purchasing Shipper TMS licenses in AppSource. Business Central Device and Device Embedded plans can also provide the TMS entitlement.

![Open the Shipper TMS product in AppSource](resources/buylicenses/buylicense1.png)

## Who needs a license

Users need a TMS entitlement and the appropriate permissions to perform these tasks.

- manually create or release Transport Requests,
- plan Transport Orders,
- work in Transport Request Load Planning, Truck Load Management, Driver Load Management, or Visual Scheduler,
- work with TMS setup, telematics, or TMS APIs.

Users who only work with standard Sales, Purchase, or Transfer documents do not need a Shipper TMS license, **even when those documents are linked to a Transport Request or Transport Order**. They can release and post the source documents, including **Receive and Invoice**, **Ship and Invoice**, and transfer shipment/receipt, with their normal Business Central license and permissions. Automatic TMS updates run as part of these operations; transport business rules still apply. See [working with linked source documents without a TMS license](source-documents.md#automatic-processing-without-a-shipper-tms-license).

Opening transport cards, planning and manually managing TR/TO still require the appropriate Shipper TMS license and permission sets. The read-only **Shipper TMS License** diagnostic page can be opened without a TMS license.

## Check a Business Central Device account

In the Business Central Device session, search for **Shipper TMS License**. Under **License and Entitlements**, check **TMS License Available** and look for **TMAS Device** or **TMAS Device Embedded** in **Assigned Shipper TMS Entitlements**. If the entitlement is present, assign the Business Central permission sets required for the work performed on that device. [Assign permission sets](assignpermissionsets.md)

## Buy the licenses

1. Open the Shipper TMS offer in AppSource.
2. Choose **Buy now**.
3. Select the pricing plan that matches your team size.
4. Complete the Microsoft purchase flow.

After the purchase, the licenses are provisioned to your Microsoft 365 tenant.

## Assign licenses to users

1. Open the **Microsoft 365 admin center**.
2. Go to **Billing** > **Licenses**.
3. Open the Shipper TMS product.
4. Choose **Assign licenses**.
5. Select the users who need access.
6. Save the change.

![Assign Shipper TMS licenses to users in Microsoft 365 admin center](resources/buylicenses/buylicense8.png)

## Verify

Search for **Shipper TMS License** and review **TMS License Available**, **Assigned Shipper TMS Entitlements**, and the permission results separately. Opening this diagnostic page does not itself prove that a license is assigned: the page is available without one.

For users who need to work directly in TMS, also confirm that the required **Transport Requests**, **Transport Orders**, or **Shipper TMS Setup** pages can be opened. See [license and permission diagnostics](setup.md#check-your-license-and-permissions).

## Related

- [Installation](installation.md)
- [Assign permission sets](assignpermissionsets.md)
