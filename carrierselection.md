---
title: "Carrier Selection"
description: "Compare carrier rates for a Transport Order and apply the best carrier to the order."
---

# Carrier Selection

Use **Carrier Selection** on an **Open** Transport Order when you want Shipper TMS to compare carriers for the current route.

The feature helps planners choose a carrier based on configured rates instead of manual estimates.

![Carrier Selection results](resources/carrierselection/screenshot-carrier-selection-results.png)

## Before you start

Make sure these items are in place:

1. **Carrier Selection Enabled** is turned on in [TMS Setup](setup.md), and **Carrier Selection Default View** is set for your planning process.
2. [Carrier Rates](carrier-rates.md) are maintained for the route legs where each carrier operates. Complete coverage is required only when the carrier must qualify for **Complete Rate Coverage**.
3. [Carrier Rate Type Mapping](carrier-rate-type-mapping.md) is configured if automatic charge lines will be created.
4. The Transport Order is **Open**.
5. Route stops are already defined.
6. If you want automatic charges, **Auto Create Charge Line** is enabled.

## Run Carrier Selection

1. Open the [Transport Order](transportorder.md).
2. Make sure the order status is **Open**.
3. Review route stops, addresses, and distance data.
4. Choose **Carrier Selection**.
5. Review the carrier rows. **Carrier Selection View** is initially filled from **Carrier Selection Default View** in TMS Setup.
6. If needed, change **Carrier Selection View** to **All Carriers**, **At Least One Matching Rate**, or **Complete Rate Coverage**. This filters only the current page session and does not update TMS Setup.
7. Open or review the cost breakdown if needed.
8. Select the carrier you want to use.
9. Confirm that **Carrier No.** and **Carrier Name** are updated on the order.
10. If automatic charge creation is enabled, review [Transport Charges](transport-charges.md).

Expected result:

- The selected carrier is written to the Transport Order.
- Any carrier visible in the current view can be selected. Selecting **All Carriers** in **Carrier Selection View** is an intentional override when a planner decides to use a carrier despite missing rate coverage.
- If the carrier is vendor-based and **Auto Create Charge Line** is enabled, Shipper TMS creates transport charge lines from the carrier selection entries.
- If automatic charge creation is not enabled, the carrier is selected but charges must be created or reviewed manually.

![Carrier Selection cost breakdown](resources/carrierselection/screenshot-carrier-selection-cost-breakdown.png)

## What the comparison can include

Carrier costs and the cost breakdown use configured rates **excluding VAT**. Maintain every carrier's rates on this basis so that differences in VAT rates or document price presentation do not affect the transport cost comparison. This is the [common TMS amount basis across Business Central localizations](transport-charges.md#amounts-exclude-vat). Check that the rates being compared also use a consistent currency basis; excluding VAT does not perform currency conversion.

The calculation can include:

- route-based rate amount,
- flat fee amount,
- fee per load,
- fee per unload,
- empty-return amount,
- carrier start or end map locations when configured on the carrier.

When you apply the result, the selected carrier is written back to the Transport Order.

If **Auto Create Charge Line** is enabled, Shipper TMS can also create charge lines on the order.

## How setup records work together

| Setup record | Why it matters |
|---|---|
| **Carrier** | Defines the provider, source vendor/customer relationship, default vehicle, default driver, and optional start or end map locations |
| **Default Vehicle** | Supplies vehicle capacity and may carry a unit type used for routing or planning |
| **Default Driver** | Gives planners a suggested driver when the carrier represents own-fleet or dedicated resources |
| **Start MAP Location No.** and **End MAP Location No.** | Add carrier depot or return legs when the rate logic uses them |
| **Carrier Rate** | Defines geographic matching and rate components |
| **Carrier Rate Type Mapping** | Maps rate components to Business Central item charges for automatic charge-line creation |
| **Item Charge Assignment** | Determines whether created charge lines must be assigned back to source document lines before posting |

## How rate matching works

Carrier Rates define both where a carrier can operate and how that route is priced. Carrier Selection looks for a matching rate for each meaningful route leg. It matches the carrier and these origin/destination fields:

- country/region code,
- county,
- city,
- post code.

The matching logic accepts a blank value on the rate as a broad rule. For example, a rate with a blank city can still match routes in several cities if the other filters match.

**From Region Code** and **To Region Code** can be stored on Carrier Rates, but they are not used by the current Carrier Selection matching logic.

## Rate coverage and view modes

Carrier Rates provide the coverage information used to filter the comparison. This supports carriers that work only in a country, city, or set of post codes without requiring a separate service-area setup.

The page shows these coverage columns:

- **Evaluated Legs**: meaningful route legs checked for the carrier;
- **Matched Rate Legs**: legs that found a Carrier Rate;
- **Missing Rate Legs**: legs that did not find a Carrier Rate;
- **Complete Rate Coverage**: whether every evaluated leg found a rate and at least one leg was evaluated.

When the page opens, **Carrier Selection View** is initialized from **Carrier Selection Default View** in TMS Setup:

| View | Carriers shown |
|---|---|
| **All Carriers** | All evaluated, unblocked carriers, including carriers with no matching rate. This is the default and preserves the behavior of existing companies. |
| **At Least One Matching Rate** | Carriers for which **Matched Rate Legs** is greater than zero. This includes both partial and complete coverage. |
| **Complete Rate Coverage** | Carriers for which every evaluated leg found a Carrier Rate and at least one leg was evaluated. |

Change **Carrier Selection View** directly on the page to apply another rate-coverage filter. The changed value lasts only for the current page session and does not update TMS Setup. Every row visible in the selected view can be selected, so **All Carriers** can be used as an intentional planning override as well as for diagnosing missing rates.

A matching Carrier Rate remains valid even when all of its pricing components, or the calculated total amount, are zero. **At Least One Matching Rate** and **Complete Rate Coverage** are determined by finding rates, not by the resulting amount.

## When automatic charge lines are created

Selecting a carrier does not always create charge lines. Shipper TMS creates charge lines only when all of these are true:

- **Auto Create Charge Line** is turned on in TMS Setup;
- the selected carrier has **Source Type** = Vendor;
- the selected carrier has a vendor **Source No.**;
- the selected carrier option has at least one non-zero cost entry;
- each non-zero cost entry has a matching [Carrier Rate Type Mapping](carrier-rate-type-mapping.md).

With automatic creation turned off, or for a carrier without a linked vendor, selecting the carrier updates the order without adding charges. A zero-value entry also creates no charge. If automatic creation finds a nonzero component with a missing mapping or a blank **Item Charge No.**, selection stops with an error. Complete the mapping and select the carrier again.

Each successful selection that generates charges appends new lines. Check **Charges** before selecting a carrier again on the same order.

## Troubleshooting

| Problem | What to check |
|---|---|
| The action is unavailable | The Transport Order must be **Open**, and **Carrier Selection Enabled** must be turned on in TMS Setup. |
| Carrier Selection returns no carriers | The current view can exclude carriers that do not meet its coverage rule. Set **Carrier Selection View** to **All Carriers**, then confirm the carrier is not blocked and the order has meaningful route legs. |
| A carrier is visible only when Carrier Selection View is All Carriers | The carrier has no matching rates. Compare **Evaluated Legs**, **Matched Rate Legs**, and **Missing Rate Legs**, then add the missing Carrier Rates if the carrier operates on those legs, or select it as an intentional override. |
| A carrier is visible with At Least One Matching Rate but not Complete Rate Coverage | The carrier has a rate for at least one leg but not every evaluated leg. Review the coverage columns and add the missing Carrier Rates if complete coverage is required. |
| A rate with Region Code does not match | Region Code is not used by the current matching logic. Use country/region code, county, city, or post code. |
| Amount is zero or unexpected | A zero amount does not make a matched rate ineligible. Check distance, empty return setup, flat fee, load/unload fees, and origin/destination filters. |
| The wrong carrier start or end point is used | Review **Start MAP Location No.** and **End MAP Location No.** on the carrier. |
| Charge lines are missing | Check **Auto Create Charge Line**, carrier source vendor, and **Carrier Rate Type Mapping**. |
| A mapping error appears | Add a mapping for each carrier selection entry type that can create a charge line. |

## Related

- [Carrier Rates](carrier-rates.md)
- [Carrier Rate Type Mapping](carrier-rate-type-mapping.md)
- [Carriers](carrier.md)
- [Transport Order](transportorder.md)
- [Transport Charges](transport-charges.md)
- [TMS Setup](setup.md)
