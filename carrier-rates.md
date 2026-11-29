---
title: "Carrier Rates"
description: "Maintain carrier rate records used by Carrier Selection on Transport Orders."
---

# Carrier Rates

Use **Carrier Rates** to define where a carrier operates and how that carrier should be priced during [Carrier Selection](carrierselection.md).

A rate can include:

- route-based rate amount,
- flat fee,
- fee per load,
- fee per unload,
- empty-return rate,
- geographic filters such as country/region code, county, city, or post code.

![Carrier Rates page](resources/carrier-rates/screenshot-carrier-rates.png)

## Before you start

Complete these setup items first:

1. Create the [Carrier](carrier.md).
2. Configure [Map Providers](mapproviders.md) if you want distance-based rates.
3. Enable carrier selection in [TMS Setup](setup.md).
4. Configure [Carrier Rate Type Mapping](carrier-rate-type-mapping.md) in TMS Setup.

## Create a carrier rate

1. Open **Carriers**.
2. Open the carrier card.
3. Choose **Carrier Rates**.
4. Create a new line.
5. Fill the origin and destination filters that define where the rate applies.
6. Fill the pricing fields your company uses.
7. Repeat for each lane, geography, or fee rule.

## Main pricing fields

Enter all rates and fees **excluding VAT**, including **Rate**, **Empty Return Rate**, **Flat Fee**, **Fee Per Load**, and **Fee Per Unload**. Carrier Selection uses these values for its cost comparison, and automatic Transport Charges retain the same basis. If a carrier quotes a price including VAT, use its amount excluding VAT when maintaining the rate. See [Amounts exclude VAT](transport-charges.md#amounts-exclude-vat) for the common TMS rule and its use across Business Central localizations.

| Field | Use |
|---|---|
| **Rate** | Distance-based rate used for the main route |
| **Empty Return Rate** | Rate used for return distance or empty return logic |
| **Flat Fee** | Fixed amount added once for the matching rate |
| **Fee Per Load** | Charge added for loading activity |
| **Fee Per Unload** | Charge added for unload stops |
| **Charge Last Stop** | Controls whether the unload fee also applies to the final unloading stop |

**Flat Fee** is added alongside distance, empty-return, loading, and unloading charges. Each matching rate record contributes its flat fee once per carrier and Transport Order, even when that rate is used on several route legs. If different rate records are used, each contributes its own flat fee. For example, 100 km at a rate of 1.00 plus a flat fee of 10.00 gives 110.00 before any other applicable charges.

Consecutive unloading lines for the same route endpoint count as one unloading stop, even when they belong to separate Transport Requests. For a customer, the ship-to code is part of the endpoint: different ship-to codes remain separate stops. Returning to an endpoint after visiting another endpoint also counts as another stop.

For example, two requests loaded at the same warehouse and unloaded consecutively at the same customer and ship-to address have one unloading stop. With **Fee Per Unload** set to 10, the unloading surcharge is 0 when **Charge Last Stop** is off, or 10 when it is on. For unloading stops A, A, B, the surcharge is 10 with the setting off, or 20 with it on.

Carrier start and end points do not add unloading stops. A missing rate for the final unloading stop does not make an earlier stop the final one; rate coverage is checked separately.

## Geographic matching

Use the origin and destination filters to make a rate more specific. Carrier Selection currently matches rates by:

1. **From Country/Region Code** and **To Country/Region Code**,
2. **From County** and **To County**,
3. **From City** and **To City**,
4. **From Post Code** and **To Post Code**.

> **Important:** **From Region Code** and **To Region Code** are available on Carrier Rates for classification and reporting, but the current Carrier Selection matching logic does not use those fields when it chooses a rate.

Start broad, then add specific rates only where they are needed:

1. country,
2. county,
3. city,
4. post code.

Avoid duplicate overlapping rates unless your carrier-pricing policy intentionally needs them.

Carrier Rates are also the source of carrier coverage. This lets you describe coverage at country, county, city, or post-code level without maintaining a separate carrier service-area table. **Carrier Selection Default View** in TMS Setup determines whether the page initially shows all evaluated carriers, carriers with at least one matching rate, or only carriers with a matching rate for every evaluated route leg.

A matched rate is valid even when its pricing components or calculated amount are zero. Rate coverage, rather than a non-zero amount, determines which coverage-filtered views include the carrier.

![Carrier Rate geographic fields](resources/carrier-rates/screenshot-carrier-rate-geographic-fields.png)

## Verify the rate

1. Open a test [Transport Order](transportorder.md) with route stops.
2. Make sure the order is **Open**.
3. Choose **Carrier Selection**.
4. Set **Carrier Selection View** to **Complete Rate Coverage** and confirm that the carrier appears.
5. Review **Evaluated Legs**, **Matched Rate Legs**, and **Missing Rate Legs**.
6. Review the calculated amount and cost breakdown.

Expected result:

- The carrier appears as a selectable option when every meaningful route leg matches the rate filters.
- The cost breakdown shows the rate components that apply to the route.
- Applying the carrier updates the Transport Order carrier fields.

If the carrier does not have rates for the complete route, set **Carrier Selection View** to **At Least One Matching Rate** to see carriers with at least one matched leg, or to **All Carriers** to include carriers with no matched legs. Visible rows remain selectable; changing this field lets a planner make an intentional exception for the current page session without changing the default in TMS Setup.

## Example: lane with distance and stop fees

This example uses one matching rate record on a route with one loading stop, one unloading stop, and an empty return leg. Enable **Charge Last Stop** on the rate to include the unloading fee.

| Component | Example value | Result |
|---|---:|---:|
| Main route distance | 120 km | Used with **Rate** |
| **Rate** | 2.00 per km | 240.00 |
| **Fee Per Load** | 25.00 | 25.00 for the loading stop |
| **Fee Per Unload** | 30.00 | 30.00 for the unloading stop |
| Empty return distance | 40 km | Used with **Empty Return Rate** when empty return applies |
| **Empty Return Rate** | 1.50 per km | 60.00 |
| **Flat Fee** | 50.00 | 50.00 |

The total is 405.00 excluding VAT. With **Charge Last Stop** turned off, the same trip totals 375.00. If **Auto Create Charge Line** is enabled, each nonzero component needs a valid [Carrier Rate Type Mapping](carrier-rate-type-mapping.md).

Include a **Flat Fee** mapping when using fixed fees with automatic charge creation. Recalculating Carrier Selection refreshes the quote; it does not update existing Transport Charges. Review those charges separately before applying a carrier again, because applying the selection adds new charge lines.

## Troubleshooting

| Problem | Check |
|---|---|
| Carrier does not appear | The current view can exclude the carrier because of missing rate coverage. Set **Carrier Selection View** to **All Carriers**, then confirm the carrier is not blocked and review the coverage columns. |
| Carrier Selection returns no carriers | Confirm the Transport Order has meaningful route legs, the order is **Open**, carrier selection is enabled, and the selected view has at least one qualifying carrier. Set **Carrier Selection View** to **All Carriers** to remove the coverage filter. |
| Amount is zero | A matched zero-valued rate can still have **Complete Rate Coverage**. Review the rate components and distance; use **All Carriers** in **Carrier Selection View** to distinguish a valid zero rate from missing coverage. |
| Rate is too high or too low | Distance, empty-return setup, fees, and geographic filters |
| A rate with Region Code is ignored | Use country/region code, county, city, or post code for matching. Region Code is not used by the current Carrier Selection matching logic. |
| Auto charge line is missing | **Auto Create Charge Line** and [Carrier Rate Type Mapping](carrier-rate-type-mapping.md) in TMS Setup |
| Mapping error when applying a carrier | Every selected rate type that creates a charge must have an item charge mapping |

## Related

- [Carriers](carrier.md)
- [Carrier Rate Type Mapping](carrier-rate-type-mapping.md)
- [Carrier Selection](carrierselection.md)
- [Transport Charges](transport-charges.md)
- [TMS Setup](setup.md)
