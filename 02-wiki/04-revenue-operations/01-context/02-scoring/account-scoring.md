---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-25
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-11-25 | status: active | trust: trusted | weight: 0.75 | source: https://blog.scalapay.com/testimonials · 05-projects/complete-your-brain/history.md -->

**How well a merchant fits Scalapay, from 0 to 100, read from its site, its checkout, its job ads and LinkedIn.** [HYPOTHESIS] The weights are our reading of the ICP and the case studies on 2026-11-25, and are re-derived after the first 30 closed deals, won and lost.

## The rows

| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Geography | [HYPOTHESIS] Italy, **10** | [HYPOTHESIS] France, Spain or Portugal, **7** | [HYPOTHESIS] Another of the ten countries, **0** |
| 2 | Industry | [HYPOTHESIS] Fashion, beauty, home, electronics, sport, children's goods or travel, **10** | [HYPOTHESIS] Another consumer sector with tickets above €100, **5** | [HYPOTHESIS] A low-margin consumer sector, **0** |
| 3 | Size | [HYPOTHESIS] Above €500,000 a year, on an enterprise offer, or a network of stores, **20** | [HYPOTHESIS] Up to €500,000 a year with its own checkout, **10** | [HYPOTHESIS] No visible traffic or catalogue, **0** |
| 4 | Their customers | [HYPOTHESIS] Consumers under 35, read from the brand's channels and products, **10** | [HYPOTHESIS] Consumers of all ages, **5** | [HYPOTHESIS] Mostly sole traders and professionals, **0** |
| 5 | Average order value | [HYPOTHESIS] €100 to €1,500 on its catalogue, **15** | [HYPOTHESIS] €1,500 to €4,000, or €50 to €100, **8** | [HYPOTHESIS] Under €50, **0** |
| 6 | The technographic tell | [HYPOTHESIS] Klarna, PayPal Pay in 3 or another instalment method on its checkout, or a finance company's credit at the till, **20** | [HYPOTHESIS] A platform with a native Scalapay plugin, Shopify, Magento, WooCommerce or PrestaShop, or Stripe or Adyen as provider, **10** | [HYPOTHESIS] A custom checkout with cards only, **0** |
| 7 | Funding or momentum | [HYPOTHESIS] A new store, a new country or a new online channel in the last six months, **5** | [HYPOTHESIS] In the last twelve, **3** | [HYPOTHESIS] None seen, **0** |
| 8 | Hiring into the function | [HYPOTHESIS] An e-commerce, digital or CRM role open, **10** | [HYPOTHESIS] One marketing role open, **5** | [HYPOTHESIS] None, **0** |

## Where each row is read

| Row | Read from |
|---|---|
| Geography | The legal seat in the site's footer, the countries it ships to |
| Industry | The site's categories, the LinkedIn industry |
| Size | The store locator, the LinkedIn headcount, the catalogue and the traffic estimate |
| Their customers | The brand's social channels and the product range |
| Average order value | The prices of the catalogue's best sellers |
| The technographic tell | The payment methods on the product page and the checkout, the e-commerce platform in the page source |
| Funding or momentum | The press and LinkedIn: store openings, new countries, a new app or marketplace |
| Hiring into the function | The careers page and LinkedIn jobs |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 6

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
