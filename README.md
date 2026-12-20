# Bert’s Coffee Co.

[The Lab](https://github.com/jamesburchill/programmable-business-lab) · [Bert’s Coffee](https://github.com/jamesburchill/pbl-berts-coffee) · [Ernie’s Packaging](https://github.com/jamesburchill/pbl-ernies-packaging) · [Oscar’s Packaging](https://github.com/jamesburchill/pbl-oscars-packaging)

**What would you pay to avoid running out of bags?**

Bert buys packaging. This repository is for the coffee company’s purchasing rules, inventory assumptions and spending limits. The question is whether a small change to those rules can keep the line running at lower total cost.

This fictional business is part of James Burchill’s [Programmable Business Lab](https://theprogrammablebusiness.com/#lab). Bert starts as both owner and manager. The company keeps its orders and obligations if the owner, manager, AI model or host changes.

## Business definition

[Business settings and rules](business.json) and [website copy and branding](website.json) are the version 1 inputs for this fictional business. These files are inert JSON. The private lab supplies the runtime and validates both files. They contain no live account data or credentials.

Prices, cash and spending limits use integer CAD cents. Quantities count individual bags. Days use the simulation clock, starting at zero. The mandate expires at the start of its specified day. The owner and manager are separate appointments even when their identifiers match.

The opening requirement is daily consumption multiplied by target days, less opening stock. The buyer considers only offers for the entire requirement within its deadline, cash reserve and cumulative spending limit. The lowest feasible price wins, with listing order breaking ties.

## Work through the order

Bert has 2,000 bags and uses 400 per day. That gives him five days of stock. His target at the start of the test is 30 days, so he needs 10,000 more bags.

| Supplier | Price per bag | Total | Delivery |
| --- | ---: | ---: | --- |
| [Ernie](https://github.com/jamesburchill/pbl-ernies-packaging) | $0.20 | $2,000 | Day 3 |
| [Oscar](https://github.com/jamesburchill/pbl-oscars-packaging) | $0.19 | $1,900 | Day 6 |

The reference order requires the full shipment by day four. Oscar’s offer misses that deadline. A separate test could let Bert negotiate a partial collection, provided the owner approves any change to the requirement.

Suppose 400 bags are ready early and count towards the original 10,000. Collection takes two hours and costs $30 in fuel. At $35 an hour, the trip consumes the entire $100 saving. What if the owner was going that way anyway?

## A rule worth testing

> Before accepting a quote, check the delivery deadline and calculate the full cost of keeping the line running.

The proposed $2,500 purchasing limit covers the whole shortage. Splitting it across orders cannot increase Bert’s authority. Compare suppliers using total cost, downtime and stockouts. Record requests for approval separately.

## Suggest a purchasing rule

Which expense would you include that Bert might overlook? Give an example where that expense changes the winning offer, and one where it doesn’t.

[Open an issue here](https://github.com/jamesburchill/pbl-berts-coffee/issues/new) with your proposed rule, your prediction and the evidence that would change your mind. Plain English is welcome. For a scenario involving several companies, [suggest a lab experiment](https://github.com/jamesburchill/programmable-business-lab/issues/new).

Use invented figures. Leave out customer names, private contracts, credentials and proprietary information. Issues are public. I may select ideas for a trial or a field note, with no guaranteed review, test or publication date.

[The Programmable Business](https://theprogrammablebusiness.com/#lab) · [Field Notes 001: Building a Synthetic Economy](https://vault.jamesburchill.com/content/2026/12/programmable-business-lab-field-notes-001-building-a-synthetic-economy/) · [James Burchill](https://jamesburchill.com/)
