---
title: "TMS Setup"
description: "Complete the core Shipper TMS setup for numbering, planning controls, map services, carrier selection, and execution."
---

# TMS Setup

Use **Shipper TMS Setup** to define the default behavior of Shipper TMS.

This page controls:

- number series,
- planning controls,
- automatic Transport Request creation,
- default transport values,
- warehouse shipment and receipt grouping,
- carrier selection,
- freight-charge behavior,
- map providers,
- proof of delivery,
- telematics access.

![Main Shipper TMS Setup page](resources/setup/setup3.png)

## How to open the page

Use one of these options:

- search for **Shipper TMS Setup**,
- open it from **Manual Setup**,
- open the assisted setup flow if your company uses guided setup.

## Minimum setup checklist

Complete these items before planners start working:

1. Fill **Transport Request Nos.**
2. Fill **Transport Order Nos.**
3. Fill **MAP Location Nos.**
4. If you print CMRs, fill **CMR Nos.**
5. Set **Default Mode of Transport**.
6. Turn on the capacity controls your company uses:
   - **Weight**
   - **Volume**
   - **Footage**
   - **Logistic Units**
7. Set **Truck Load Time Slot Profile** if you use Truck Load Management or Driver Load Management.
8. Select the **Map Provider** and enter the required key.
9. Choose **Check TMS Settings**.

Expected result:

- Transport Requests and Transport Orders can be numbered.
- Planners can release requests and create orders without missing setup errors.
- Route, distance, carrier selection, warehouse, PoD, and telematics features are enabled only when their required setup exists.

## Setup by process

| If your company uses | Set up these areas |
|---|---|
| Basic request and order planning | Number series, default mode of transport, source document behavior |
| Capacity control | Weight, volume, footage, logistic unit controls, item data, vehicle capacity |
| Own fleet planning | Vehicles, drivers, truck-load time-slot profile, depots, driver requirement |
| External carrier selection | Carriers, carrier rates, carrier selection enabled, carrier rate type mapping |
| Warehouse execution | Business Central warehouse setup, source document locations, Warehouse Shipment Grouping, Warehouse Receipt Grouping, Transport Order release process |
| Route and distance | Map provider, API key, map locations, distance matrix |
| Truck-aware routing | Azure Maps, vehicle routing profiles, vehicle unit types |
| Proof of delivery | Transport execution status profile and status setup |
| Telematics | Telematics provider setup, carrier setup code, vehicle and driver mapping |

## Settings most teams use

| Area | What to review |
|---|---|
| **Number Series** | Transport Request, Transport Order, Map Location, and CMR numbering |
| **Control** | Capacity dimensions enforced during planning |
| **Transport Requests** | Separate automatic request creation switches for sales and purchase orders, invoices, credit memos, and return orders; a separate switch for transfers |
| **Transport Orders** | Default transport mode, charge assignment type, warehouse shipment and receipt grouping, and driver requirement before truck-load release |
| **Transport Condition** | Item attributes used to separate incompatible cargo |
| **Carrier Selection** | Carrier comparison, rate-type mapping, and automatic charge-line creation |
| **Proof of Delivery** | PoD enablement and the transport execution status profile |
| **Map Provider Settings** | Google Maps or Azure Maps credentials |

## Number series format warnings

When you select **Transport Request Nos.**, **Transport Order Nos.**, **MAP Location Nos.**, or **CMR Nos.**, Shipper TMS warns if the series contains characters that Business Central can interpret as filter operators: `*`, `?`, `|`, `&`, `<`, `>`, `=`, `@`, `(`, `)`, `'`, or `..`. A single full stop is allowed. For example, use a format such as `TR0001` instead of `TR*0001`.

The warning identifies the series, line, starting date, field, and value to review. It checks **Starting No.**, **Last No. Used**, and **Ending No.** on all series lines, including future lines. Closed lines are marked as historical. For Transport Requests and Transport Orders, it also checks the directly related series that users can select.

Warnings do not block saving setup, issue a number, or change existing numbers. Choose **Check TMS Settings** to repeat the check, including a configured optional **CMR Nos.** series. Repeat it after editing series lines or relationships. Review any warning and use a number format without these characters for future numbering.

This check covers saved series settings. Existing document numbers, manually entered numbers, and numbers produced by custom numbering implementations need separate review; a clear result does not establish that all numbers are safe for every operation.

If your permissions do not allow reading series lines or relationships, the warning identifies what could not be checked. Ask an administrator with access to those settings to run the check.

## Automatic Transport Requests by document type

In **TMS Setup → Transport Requests**, choose automatic creation separately for each document type:

| Sales | Purchases |
|---|---|
| **Sales Orders** | **Purchase Orders** |
| **Sales Invoices** | **Purchase Invoices** |
| **Sales Credit Memos** | **Purchase Credit Memos** |
| **Sales Return Orders** | **Purchase Return Orders** |

Each switch controls new Transport Requests when that document type is released, including release during posting. For example, enable orders and return orders while leaving invoices and credit memos off. Sales and purchase choices are independent. Transfer orders use **Auto Create Transport Request for Transfer** in the **Transport Requests** section. Quotes and blanket orders do not automatically create requests.

Sales and purchase documents must also have **Transport Request Policy = Automatic Allowed**. **Manual Only** and **Not Allowed** still prevent automatic creation even when the relevant setup switch is on. Turning a setup switch off does not block manual creation when the document policy permits it. For sales, purchases and transfers, it also does not disable reconciliation of existing request lines and addresses when the source is released again. With automatic creation off, new source lines are included through manual request creation or planning. See [changing a source document](source-documents.md#change-and-release-a-source-document-again).

Automatic creation and synchronization during source release also apply when the user has no Shipper TMS license. The user must have the Business Central license and permissions needed for the source operation. Access to manual TMS commands and pages remains separate. See [automatic processing without a Shipper TMS license](source-documents.md#automatic-processing-without-a-shipper-tms-license).

The automatic credit memo created by sales **Correct/Cancel** keeps **Not Allowed**, regardless of the **Sales Credit Memos** switch. See [correcting or canceling a posted sales invoice](source-documents.md#correct-or-cancel-a-posted-sales-invoice).

On a new installation, all eight switches are off. During the first data upgrade that introduces these switches, each former sales or purchase setting is copied to all four types in its group. Reinstalling with retained data also performs this one-time migration if it has not run yet. An enabled sales setting therefore initially enables all four sales types; an off setting leaves all four off. Later upgrades and reinstalls preserve your individual choices. Review the switches after upgrading and turn off the types that should be planned manually.

## Transfer planning defaults

In **Shipper TMS Setup**, open **Transport Requests** and find **Transfer Planning Source** under **Transfer Orders**. Choose which warehouse supplies the **Geographic Zone Code**, **Route No.**, and **Route sequence** for a transfer.

| Value | Warehouse supplying the defaults |
|---|---|
| **Transfer-from Location** | The sending warehouse (default) |
| **Transfer-to Location** | The receiving warehouse |

Selecting a different warehouse on the configured side fills all three fields under **Transportation > Route** on the Transfer Order. You can edit them while the order is **Open** and the transfer fields are editable, before partial shipment. For example, with **Transfer-from Location** selected, you can enter a route for this trip and then change the receiving warehouse without losing that route.

When you create a Transport Request, it copies the three values saved on the source document, including a blank zone or route and a sequence of zero. A change to **Transfer Planning Source** takes effect the next time you select a different warehouse on the configured side.

When you first update to a version with the common zone, Shipper TMS fills an empty **Geographic Zone Code** on existing Transfer Orders, Posted Transfer Shipments, and Posted Transfer Receipts from the saved **To Geographic Zone Code**, if one exists. Review the common zone on older documents before using them for a new request. See [transfer zone and route](transportrequest.md#transfer-zone-and-route).

## Setup decisions that change daily work

Some setup fields change what planners can do, when they are blocked, or which follow-up documents are created. Decide these before go-live and review them with the planning and finance teams.

| Setting | What it changes for users | Typical choice | Change it when |
|---|---|---|---|
| **Carrier Selection Enabled** | Shows Carrier Selection on **Open** Transport Orders | On when carrier rates are maintained | Turn it off if carrier choice is always manual |
| **Carrier Selection Default View** | Controls which evaluated carriers are visible when Carrier Selection opens | **All Carriers** preserves the existing behavior; use a coverage-filtered view when planners usually need a shorter list | Change it when the team wants partial or complete Carrier Rate coverage to be the normal starting point |
| **Auto Create Charge Line** | Creates transport charge lines after a carrier is selected | On for rate-driven freight cost | Turn it off if users enter charges manually |
| **Carrier Rate Types Mapping** | Controls which item charge is used for each selected rate component | Required when automatic charge lines are used | Add or change [Carrier Rate Type Mapping](carrier-rate-type-mapping.md) records when finance changes item charge rules |
| **Check Planning Date on Release** | Blocks source document release when the required planning date is missing | On for controlled planning | Turn it off only for testing or exception-heavy processes |
| **Create Transport Requests Before Transport Orders** | Controls whether **Create Transport Order** on source documents can create or prepare Transport Requests first | Off for planner-controlled request release; on for one-click order creation | Turn it on when users should not manage Transport Requests separately. Missing requests are created in **Released** status, and existing **Open** requests are released and included. When off, only existing **Released** requests are used and **Open** requests must be released manually |
| **Require Driver Before Release** | Blocks truck-load release when no driver is assigned | On for own-fleet execution | Turn it off for external-carrier operations where driver data is not maintained |
| **Warehouse Shipment Grouping** | Controls whether outbound requests create separate shipments or share one shipment per Transport Order and shipping location | **By Transport Request** preserves existing behavior | Select **By Transport Order and Location** when the warehouse should receive one shipment document for the truck's load at each warehouse |
| **Warehouse Receipt Grouping** | Controls whether inbound requests create separate receipts or share one receipt per Transport Order and receiving location | **By Transport Request** preserves existing behavior, including Purchase Order receipts per request and source location | Select **By Transport Order and Location** when the warehouse should receive one inbound document for the truck at each receiving warehouse |
| **Build Estimated Logistic Units** | Builds estimated logistic unit information for planning and capacity review | On when unit estimates support planning | Turn it off if logistic units are maintained only later in the warehouse process |
| **Split Delivery Note by Transport Condition** | Groups Delivery Note By Drop output by transportation condition | On when separated cargo needs separated paperwork | Turn it off when one delivery note per drop is enough |

## Warehouse shipment grouping

In **Transport Orders**, choose **Warehouse Shipment Grouping**:

- **By Transport Request** is the default and preserves request-based shipment creation.
- **By Transport Order and Location** creates one Warehouse Shipment per Transport Order and shipping location. For transfers this is the **Transfer-from Code**. The document contains the eligible quantities allocated to that trip.

The setting is used when a planner chooses **Create Warehouse Documents** on a **Released** Transport Order. It does not create shipments automatically, change Warehouse Receipts, or merge documents that already exist. Existing companies keep **By Transport Request** after updating the extension.

See [Warehouse Documents](warehouse-documents.md#choose-how-shipments-are-grouped) for quantity handling, request allocations, and the behavior of repeated creation.

## Warehouse receipt grouping

In **Transport Orders**, choose **Warehouse Receipt Grouping** independently of the shipment setting:

- **By Transport Request** is the default and preserves existing receipt creation. Purchase Order receipts remain separate for each request and source-line **Location Code**.
- **By Transport Order and Location** creates one Warehouse Receipt per Transport Order and receiving location in each run. For transfers this is the **Transfer-to Code**. The document contains the eligible quantities allocated to that trip and available to receive.

The receiving location must require receipt handling. Purchase Order requests can use any consignee type; Sales Return Order requests require a location as consignee. Earlier receipts remain source history and are not attributed to the new Transport Order's allocations.

**Create Warehouse Documents** on a **Released** Transport Order reads this setting for each run. In either mode, a planner can create another receipt when more allocated transfer goods enter transit or a receipt created elsewhere releases quantity. Existing companies keep **By Transport Request** after updating.

See [Warehouse Documents](warehouse-documents.md#choose-how-receipts-are-grouped) for receipt quantities, partial posting, and allocation history.

## Default charge assignment methods

**Default Charge Assignment Type** offers Equally, By Weight, By Volume, By Footage, By Distance, and By Number of Logistic Units for allocation between Transport Requests and stops. **By Amount** is not available for this level of allocation. The separate **Default Item Charge Assignment Type** still supports By Amount for allocation within each request's source item lines.

If an earlier version saved By Amount as **Default Charge Assignment Type**, select a supported method before using automatic allocation. Existing settings and saved allocations are not changed automatically. See [Transport Charges](transport-charges.md#allocate-a-charge).

## Admin field reference

| Field group | What it controls |
|---|---|
| **Number Series** | Numbering for Transport Requests, Transport Orders, Map Locations, CMRs, and related documents |
| **Default Values** | Default mode of transport, charge assignment type, planning defaults, and other values copied into new documents |
| **Auto-Creation Rules** | Independent sales and purchase switches for orders, invoices, credit memos, and return orders, plus a transfer-order switch |
| **Carrier Selection** | Carrier comparison availability, its default rate-coverage view, automatic charge-line creation, and carrier rate type mapping |
| **Charges** | Default charge assignment behavior and posting-related charge requirements |
| **Map Provider** | Selected provider for geocoding, route display, and distance calculation |
| **Azure Maps** | Subscription key, geo scope, and truck-aware routing support |
| **Capacity Controls** | Weight, volume, footage, logistic unit, compartment, and transportation-condition controls |
| **Route Optimization** | Route, route sequence, load sequence, and scheduled time optimization behavior |
| **Proof of Delivery / Execution** | Execution status profile and PoD-related status behavior |
| **Reports** | Report and layout selections for seven transport document categories, plus the action to restore standard reports |
| **Logistic Units** | Estimation and capacity behavior driven by unit types |
| **Extension Upgrade Log** | Setup and data checks after extension updates |

## Clear the TMS log

Choose **Extension Upgrade Log** on **Shipper TMS Setup** to open **Log (TMS)**. Choose **Clear Log** and confirm to permanently delete all TMS log entries in the current company, including entries hidden by page filters. Choose **No** to keep the entries. The list refreshes after deletion.

## Recommended first-run sequence

1. Set the number series.
2. Select the capacity controls you will enforce.
3. Choose which sales and purchase document types create requests automatically on release, and set the separate transfer-order switch.
4. Fill defaults such as **Default Mode of Transport**, **Truck Load Time Slot Profile**, and **Default Charge Assignment Type**.
5. Configure [Map Providers](mapproviders.md).
6. If you use Azure truck-aware routing, configure [Vehicle Routing Profiles](vehicle-routing-profiles.md).
7. If you use carrier comparison, configure [Carrier Rates](carrier-rates.md) and [Carrier Rate Type Mapping](carrier-rate-type-mapping.md).
8. If you use PoD or driver updates, configure [Statuses and Status Profiles](statuses.md).
9. If you use telematics, configure [Telematics](telematics.md).
10. Choose **Check TMS Settings**.

## Carrier selection settings

Use this section only when your company maintains carrier rates.

| Setting | Use |
|---|---|
| **Carrier Selection Enabled** | Shows Carrier Selection on Open Transport Orders |
| **Carrier Selection Default View** | Sets the rate-coverage filter applied when Carrier Selection opens |
| **Auto Create Charge Line** | Creates transport charge lines when a carrier is selected |
| **Carrier Rate Types Mapping** | Opens/counts the mappings from carrier rate types to Business Central item charges |

![Carrier Selection settings in TMS Setup](resources/setup/screenshot-tms-setup-carrier-selection-settings.png)

Choose one of these values for **Carrier Selection Default View**:

| Value | Carriers shown when the page opens |
|---|---|
| **All Carriers** | All evaluated, unblocked carriers, including carriers without a matching rate. This is the default and preserves the behavior of existing companies. |
| **At Least One Matching Rate** | Carriers with a matching Carrier Rate for at least one evaluated route leg. A positive amount is not required. |
| **Complete Rate Coverage** | Carriers for which every evaluated route leg has a matching Carrier Rate. The route must contain at least one evaluated leg. |

The setup value initializes **Carrier Selection View** when the Carrier Selection page opens. Planners can change that field to filter the current page session without changing TMS Setup.

If carrier selection is enabled but rate-type mapping is missing, **Check TMS Settings** should be treated as a blocker before go-live.

The old **Auto Create Item Charge** field is no longer used. The item charge now comes from [Carrier Rate Type Mapping](carrier-rate-type-mapping.md).

## Check TMS Settings output

Choose **Check TMS Settings** after changing setup or before go-live.

The check reviews:

- required number series for Transport Requests, Transport Orders, and MAP Locations;
- number-format warnings for those series and a configured **CMR Nos.** series;
- default mode of transport for Transport Orders;
- map provider readiness;
- carrier selection readiness and carrier rate type mappings;
- transport request auto-creation and planning-date release checks.

Expected result:

- **TMS setup check passed** means the required setup is present. Number-format warnings can still be shown and should be reviewed.
- **TMS setup check found blocking issues** means planners can hit setup errors. Fix the listed blocking items before the process is handed to users.
- Number-format warnings are advisory and do not count as blocking issues.

![TMS Setup readiness check result](resources/setup/screenshot-tms-setup-readiness-check.png)

## Useful actions

| Action | Use it for |
|---|---|
| **Check TMS Settings** | Validate whether the minimum required setup is complete |
| **Change Log** | Open the Shipper TMS release notes in your browser. [Change Log](change-log.md) |
| **Reports → Report Selections** | Choose reports and layouts for Loading Manifest, Packing List, Bill of Lading, Summary, Delivery Note, Returns, and CMR |
| **Reports → Set default reports** | Restore the standard report IDs in their default sequence positions; additional rows remain |
| **Telematics Setups** | Open provider connections for Geotab, Samsara, or Webfleet |

**Report Selections** opens **Shipper TMS - Report Selection**. The standard setup contains seven reports across seven usages. **Delivery Note** contains only **Delivery Note By Drop**.

Installation, updates, and reinstalls remove assignments of the discontinued Delivery Note report from its former and current categories, then populate entirely empty categories. Other report and layout choices remain. **Set default reports** performs the same cleanup and explicitly restores the standard sequence positions; it preserves other additional rows and preserves a row's layout when its report ID is already the standard one. See [reports and document layouts](reports.md#choose-reports-and-layouts) for account-specific layouts, defaults, and update checks.

## Verify setup

1. Search for **Transport Requests** and confirm the page opens.
2. Search for **Transport Orders** and confirm the page opens.
3. Create a test [Map Location](maplocation.md) and geocode it.
4. Create a test [Transport Request](transportrequest.md).
5. Create a test [Transport Order](transportorder.md).
6. Run **Get Transport Time & Distance** on the request or order.

Expected result:

- No setup validation error appears.
- Test documents receive numbers from the configured number series.
- Distance and duration update when the route and map provider are valid.
- The planning page that your team uses shows the test request or order in the expected period.

## Check your license and permissions

Search for **Shipper TMS License** to open your read-only access card. The page is available even when you have no Shipper TMS license or named TMS permission set.

The card shows the current user and company, installed Shipper TMS version, license availability, the Unlicensed entitlement, detected Shipper TMS entitlements, and assignment of **Shipper TMS User**, **Shipper TMS Admin**, and **Shipper TMS API**. Effective card, write, and API-page access are shown separately: custom permission sets or SUPER can provide access without one of these named sets.

**Assigned Shipper TMS Entitlements** checks only the known, active entitlement definitions included with this version of Shipper TMS. It is not a list of entitlements from every installed application. **Unavailable** means a check could not be completed in the current session; it does not mean that the license or permission is absent. API-page access does not test authentication or every API operation.

Choose **Refresh** to collect a new snapshot. Choose **Download Summary** to save the same results as a text file for your administrator, or copy the multiline summary. The page reports access and does not assign licenses or change permissions.

## Troubleshooting

| Problem | What to check |
|---|---|
| A request or order number is not assigned | Fill **Transport Request Nos.** or **Transport Order Nos.** and confirm the number series allows automatic numbering. |
| A number series format warning appears | Review the reported series line and choose a future number format without filter characters. Re-run **Check TMS Settings** after changing the series or its relationships. |
| Users cannot open TMS pages | Search for **Shipper TMS License**, download the summary, and ask the administrator to check the license and permission-set results separately. |
| Carrier Selection is unavailable | Turn on **Carrier Selection Enabled** and keep the Transport Order **Open**. |
| Carrier Selection creates no charge lines | Turn on **Auto Create Charge Line**, configure [Carrier Rate Type Mapping](carrier-rate-type-mapping.md), and use a vendor-based carrier. |
| Truck Load Management has no slots | Fill **Truck Load Time Slot Profile** and review vehicle scheduling setup. |
| Distance does not calculate | Check map provider, API key, mode of transport, map locations, and coordinates. |
| Posting is blocked by charges | Review default charge assignment type, transport charge source links, and unposted source charge lines. |

## Related

- [Map Providers](mapproviders.md)
- [Vehicle Routing Profiles](vehicle-routing-profiles.md)
- [Carrier Rates](carrier-rates.md)
- [Carrier Rate Type Mapping](carrier-rate-type-mapping.md)
- [Carrier Selection](carrierselection.md)
- [Transport Charges](transport-charges.md)
- [Telematics](telematics.md)
