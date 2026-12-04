---
status: emergent
scope: company
description: "The accounts that are out, general and per segment"
last-reviewed: 2026-11-25
tags: [foundations, audience, icp]
related: []
---

# Exclusion rules

<!-- ground-default: observed: 2026-11-25 | status: active | trust: trusted | weight: 0.75 | source: https://blog.scalapay.com/pagamenti-a-rate-con-scalapay · 05-projects/complete-your-brain/history.md -->

**An account is out when it sells a category Scalapay refuses, has traded for less than six months, has its seat outside the ten countries Scalapay accepts, or sells only to companies.** [HYPOTHESIS] The account that passes every row and should still not be worked is a shop of small tickets and thin margins, groceries the clearest case, which reads 4.99% plus €0.35 against its margin and wants the card fee it already pays; read from the CEO's words on low-margin sectors.

## General exclusions

<!-- source: https://blog.scalapay.com/pagamenti-a-rate-con-scalapay · https://italiaeconomy.it/scalapay-lunicorno-italiano-dei-pagamenti-a-rate/ · https://www.aosom.es/page/scalapay -->
| Exclusion | Fails when |
|---|---|
| A refused category | The shop sells weapons, prescription drugs, cryptocurrencies, gift cards or gambling products |
| Too young | The company has been registered with the Chamber of Commerce for less than six months |
| A seat outside the ten countries | The legal seat is outside Italy, France, Spain, Germany, Austria, Finland, the Netherlands, Belgium, Portugal and Ireland |
| Business buyers only | [HYPOTHESIS] The shop sells only to companies, which cannot pay with Scalapay; read from a merchant's own FAQ |
| Small tickets on thin margins | [HYPOTHESIS] An average order under about €50 in a sector where "le commissioni possono incidere significativamente", groceries and staples above all; read from the CEO in 2025-03 |

## Online challengers exclusions

| Exclusion | Fails when | The question that settles it |
|---|---|---|
| No checkout of its own | [HYPOTHESIS] The shop sells only on marketplaces, where the marketplace owns the payment | "Do you sell on your own site, or only on Amazon, eBay or Zalando?" |
| No way to install it | [HYPOTHESIS] A custom site with no developer and no agency to integrate the API | "Which platform runs your shop, and who installs a plugin for you?" |
| Tickets too small | [HYPOTHESIS] An average order under about €50, where the fee takes the margin | "What is your average order value?" |

## Store chains exclusions

| Exclusion | Fails when | The question that settles it |
|---|---|---|
| Bound to another provider | The chain has signed an exclusive with another pay-later provider, as Klarna's standard European agreement asks | "Does your contract with your current instalment provider make it your only one?" |
| Stores that decide alone | [HYPOTHESIS] A franchise network where each store picks its own payment methods, with no head office to sign for all | "Who decides the payment methods in the stores, head office or each store?" |
| Tills with no contactless | [HYPOTHESIS] Old tills that read no contactless card, so the virtual card cannot be used and only the barcode is left | "Do your tills accept contactless and phone payments?" |

## Travel sellers exclusions

| Exclusion | Fails when | The question that settles it |
|---|---|---|
| Paid at the stay | [HYPOTHESIS] The customer pays at the hotel or on departure, so there is no payment at booking to split | "When does your customer pay, at booking or at the stay?" |
| No booking engine of its own | [HYPOTHESIS] An agency that sells only through other operators' engines, where it does not choose the payment methods | "Do your customers pay on your own site or booking engine?" |
| A software that cannot take it | [HYPOTHESIS] A booking or hotel software with no Scalapay integration and no developer to add one | "Which booking or hotel software do you run?" |

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], who does fit
- `01-foundations/02-audience/02-segments/`, the segments these exclusions are written for
- [[02-wiki/03-sales-enablement/01-context/01-sales-process/qualification.md]], what only a conversation can settle
- [[01-foundations/01-identity/identity.md]], what the company refuses to be, as opposed to who it refuses to sell to
