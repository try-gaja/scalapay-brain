---
status: emergent
scope: company
description: "Scalapay voice evidence from 54 public sources"
last-reviewed: 2026-11-25
tags: [research, onboarding]
related: []
---

# Scalapay, voice from public sources

Fetched 2026-11-25, 54 sources. Quotes are in the language published (Italian unless marked). LinkedIn text came back from the search tool with bold mathematical letters, which are written here as plain letters; the words are unchanged. Fetch method per row is in Sources. This file adds to what is already held and does not repeat it: the brand narrative (brand concept, four values, tone sentence, consumer motto) is in [[05-projects/complete-your-brain/01-research/2026-11-25-scalapay-company.md]], the merchant-page claims and case-study figures are in [[05-projects/complete-your-brain/01-research/2026-11-25-scalapay-narrative.md]] and [[05-projects/complete-your-brain/01-research/2026-11-25-scalapay-audience.md]]. Where a line below touches a held fact it says "held". Reading order: the look read from files, then the words per surface, then the subjects and counts, then the asks, then the rhythm. The audience of each surface is named on each line: consumer (the shopper), merchant (the seller who would integrate Scalapay), or both.

Budget used: 8 scraper calls (Playwright 6, Firecrawl 2; one Playwright call read two pages, the merchant page and the blog list) and 8 search calls (Exa). The logo and palette image files were downloaded with curl and read as images; that is not a scraper call. The brand book itself is a Google Drive file and was not opened.

## 02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md

### The official files, Scalapay Universe (audience: merchants and agencies, "Marketing Toolkit")
- The page that holds the identity is titled "Brand Elements" in the navigation of the French and Italian versions and "Brand Assets" in the English navigation, and the English address of that page returns a 404. · observed · https://universe.scalapay.com/brand/brandelements/?lang=fr (Playwright)
- Intro: "Nous aidons nos partenaires à créer de meilleures expériences d'achat pour leurs clients." · said · https://universe.scalapay.com/brand/brandelements/?lang=fr
- Intro, second paragraph: "Vous trouverez ici tous les logos de Scalapay, la palette de couleurs, les bannières et bien d'autres choses encore, à des fins de stratégie de marque et de marketing." · said · same URL
- The list of identity items on the page: Primary Logo, Logo Animation (Extended, Synthetic), Logo Badge, Logo E-Commerce Badge, Logo E-Commerce Payment Method Card, Logo Collaboration, Logo Partnership, Logo With Poppins Tagline, Typeface, Primary Color Palette, Secondary Color Palette, Graphic Elements · observed · same URL
- Each logo download carries the line "Ici vous pouvez trouver les fichiers .png et .svg avec quelques conseils", so usage guidance ships inside the zip files, which were not opened. · observed · same URL
- The Brand Book is not a page of the site: its navigation link points to a Google Drive file. · observed · https://drive.google.com/file/d/1rCL2lDtgs3dqoSyZCG1bd8nhY7m80Vd4/view (link read, file not opened)
- The Marketing Toolkit home offers five banner packs as zip files (Payez en 3, Payez en 4, Payez en 3 ou 4, Payez jusqu'en 12, Payez maintenant) with the line "Téléchargez un fichier .zip contenant tous les formats des bannières pour votre plateforme." · said · https://universe.scalapay.com/?lang=fr (Playwright)

### The palette as published (read from the palette image files, hex printed on the cards)
- Primary: #F7CBCF, named "Pretty Pink", Pantone 495 C, RGB 247 203 207. · said · https://universe.scalapay.com/wp-content/uploads/2022/08/Scalapay_core_colors_palette_2.png (downloaded, read as image)
- Primary: #FBE8E9, named "Rosè All Day", Pantone 705 C, RGB 251 232 233. · said · same file
- Primary: #FFFFFF, named "Snow White", RGB 255 255 255. · said · same file
- Primary: #000000, named "Little Black Dress", RGB 0 0 0. · said · same file
- Secondary: #8994f5, named "The Grape Gatsby", Pantone 2715 C, RGB 137 148 245. · said · https://universe.scalapay.com/wp-content/uploads/2022/08/color_secondary_sp.png (downloaded, read as image)
- Secondary: #64CBF9, named "Breakfast At Tiffany's", Pantone 2985 C, RGB 100 203 249. · said · same file
- Secondary: #F4D84E, named "Yellow Submarine", Pantone 129 C, RGB 244 216 78. · said · same file
- The palette sources are also offered as Adobe Illustrator files in the zips "Scalapay_colors_palette-1.zip" and "Scalapay_colors_palettes.zip", which were downloaded and not parsed. · observed · https://universe.scalapay.com/wp-content/uploads/2022/09/Scalapay_colors_palette-1.zip

### The typefaces as published
- Two typefaces are shown on the page as images: Poppins (https://universe.scalapay.com/wp-content/uploads/2022/08/poppins-1.png) and Fraunces (https://universe.scalapay.com/wp-content/uploads/2022/08/fraunces.png). The page gives no role for either one in its text. · observed · https://universe.scalapay.com/brand/brandelements/?lang=fr (Playwright, images read)
- The typeface download holds Poppins in three files, Poppins-Regular.otf, Poppins-SemiBold.ttf and Poppins-Bold.ttf, and Fraunces as two variable fonts (upright and italic, axes SOFT, WONK, opsz, wght) plus a folder of static cuts from Thin to Black in the 9pt, 72pt and 144pt optical sizes, Soft and SuperSoft included. · observed (file names in the zip) · https://universe.scalapay.com/wp-content/uploads/2024/12/Scalapay_Typeface.zip (curl, unzipped)

### The look as built, consumer site (audience: consumer, with a merchant teaser), read from the stylesheet
- Hex values counted in the home page's three linked stylesheets, 984,470 characters in all, top of the list as returned: #fff 226, #000 97, #2c2629 76, #272727 47, #5666f0 27, #ebebff 26, #4552c0 20, #f7cbcf 19, #3a4045 18, #f6f7fb 16, #ccf 15, #f6d2d5 13, #d9d9d9 13, #585151 12, #fbe8e9 11. · observed (stylesheet read, counted in the browser) · https://cdn.prod.website-files.com/614b9948e0cc06785c60efe7/css/scalapay-main.shared.a1b0f3ee5.min.css
- Fonts in use, from the computed style of every element on the home page: Poppins 400 on 2172 elements, Poppins 500 on 357, Poppins 600 on 323, Poppins 700 on 107, and the icon font webflow-icons once. No other family renders. · observed (Playwright, computed style) · https://www.scalapay.com/it
- Fonts loaded: the page requests Google Fonts "Montserrat:100 to 900 with italics, Fraunces:300,400,500,600,700, Nunito:300,400,500,600,700, Poppins:300,400,500,600,700, Source Sans Pro:300,400,500,600,700". The same stylesheet declares font faces for Degular (100 to 900), GT Alpina Standard Bold and Bold Italic, Apercu Bold and Light, and Ohno Fatface 24 pt, all reported "unloaded" by the browser on this page. · observed (stylesheet query and document.fonts) · https://www.scalapay.com/it
- The site is built in Webflow, in custom styles, and is not a public UI kit's token block; the hex values above live in hardcoded rules. · observed (asset host and stylesheet name) · https://www.scalapay.com/it
- The page meta carries theme-color "#f7cace". · observed · https://www.scalapay.com/it (Firecrawl metadata)
- Logo file on the page: https://cdn.prod.website-files.com/614b9948e0cc06785c60efe7/629dcbf22bc48009ef78b672_Logo_Scalapay.svg, alt text "Scalapay logo". Favicon: https://cdn.prod.website-files.com/614b9948e0cc06785c60efe7/67c9cc3f4506acdef5bdf6a0_favicon-32px.png. · observed · https://www.scalapay.com/it (Firecrawl)
- Logo files on Universe: https://universe.scalapay.com/wp-content/uploads/2022/08/Scalapay_Logo_Primary_Black_1.png, https://universe.scalapay.com/wp-content/uploads/2022/08/Scalapay_Logo-white_1.png, badge in pink, white and black (Logo_E-Commerce_Badge_pink.png, _white.png, _black.png). · observed · https://universe.scalapay.com/brand/brandelements/?lang=fr
- The merchant-page logo is an inline SVG wordmark with a diamond-shaped mark to the left, 132 by 25 in its view box, drawn in the text colour. · observed · https://blog.scalapay.com/pagamenti-a-rate-con-scalapay (Firecrawl)

### The look as built, merchant page (audience: merchant), read from the stylesheet
- Hex values counted in the page's styles (one linked Google Fonts sheet and the inline style blocks), top of the list as returned: #fff 66, #000 15, #f5fbfd 5, #5666f0 5, #6d7183 4, #f9f9ff 4, #4340c1 4, #e2505c 4, #e3f2f7 4, #277d92 4, #7a6700 4, #272727 2, #a6a9b2 2, #e0e3ee 2. · observed (stylesheet and inline blocks read, counted in the browser) · https://blog.scalapay.com/pagamenti-a-rate-con-scalapay
- Fonts: Google Fonts "Poppins:wght@400;500;600;700" is the one linked sheet, and the computed style gives Poppins 400 on 353 elements, 500 on 117, 600 on 96, 700 on 83. The page also declares JetBrains Mono, Georgia and a generic monospace in rules, used on one element each. · observed (Playwright) · https://blog.scalapay.com/pagamenti-a-rate-con-scalapay
- Primary pink is not among the page's most frequent hex values; the colour that repeats is the blue-violet #5666f0. · observed (the count above) · same URL

### The derived read, the scraper's branding format, kept as returned
- Home page, returned: colorScheme "light"; primary "#5666F0"; secondary "#EBEBFF"; accent "#5666F0"; background "#FFFFFF"; textPrimary "#272727"; link "#5666F0"; fonts "Poppins" role body; font sizes h1 30px, h2 20px, body 14px; border radius 16px; buttonPrimary background "#FFFFFF" with text "#5666F0" and border "#5666F0", radius 100px; buttonSecondary background "#F7CACE" with text "#3A4045" and border "#3A4045"; personality tone "modern", energy "low", targetAudience "shoppers"; confidence colours 0.9367, overall 0.698. · observed (derived) · https://www.scalapay.com/it (Firecrawl branding)
- Merchant page, returned: primary "#5666F0"; secondary "#6D7183"; accent "#5666F0"; background "#FFFFFF"; textPrimary "#272727"; fonts "Poppins" role body; font sizes h1 64px, h2 42px, body 18px; border radius 18px; buttonPrimary background "#5666F0" with text "#FFFFFF", radius 999px; designSystem framework "bootstrap"; brandName "Vendi con Scalapay"; personality tone "modern", energy "medium", targetAudience "businesses"; confidence colours 0.953, overall 0.977. · observed (derived) · https://blog.scalapay.com/pagamenti-a-rate-con-scalapay (Firecrawl branding)

### Voice principles, the company's own statement (held, with the page it came from)
- Held: "A unique visual, a strong, friendly fresh and human tone of voice that goes and expressing love and care for those who trust in Scalapay." · said · https://universe.scalapay.com/brand/narrative/
- The About text of the company page: "Since 2019, Scalapay has become one of Europe's favourite Buy now, Pay later solutions ⭐ (4.8/5 on Trustpilot)." · said · https://linkedin.com/company/scalapay (Exa search)
- The same About text, second sentence: "Our customers split their purchases up to 36 installments at over 15,000 brands, online and in store, enjoying a smooth and reassuring shopping experience." · said · same URL

### The words on the consumer home (audience: consumer)
- Hero, two lines: "If you love it, scalapay it" and "Quello che ami in 4 rate, senza interessi". · said · https://www.scalapay.com/it (Playwright)
- Page description: "Con Scalapay compri quello che ami e ti prendi tutto il tempo per pagarlo. Online e in negozio. In modo semplice e sicuro." · said · https://www.scalapay.com/it (Firecrawl metadata)
- How it works, step 2: "Per creare un account ci vogliono 2 minuti, e 0 documenti. Non male eh?" · said · https://www.scalapay.com/it
- How it works, step 3 header: "Acquista il prodotto che vuoi e prenditi tutto il tempo per pagarlo". · said · same URL
- How it works, step 3 line: "Paga il tuo ordine a rate con scadenza mensile. Senza interessi". · said · same URL
- App block: "Gestisci i tuoi acquisti facilmente e tieni tutto sotto controllo." · said · same URL
- Promo carousel titles, each with a body and an emoji, and the same closing line: "Muoviti adesso. Paga dopo 🚴🏻" and "Il brand che vuoi, al prezzo che cercavi." and "Porta il design a casa tua, paga in 3 o 4 rate", all closed by "👉 Scopri di più 👈". · said · same URL
- Promo body sample: "Scalapay è ora su AliExpress 🎉 Casa, Moda, Beauty, Giochi... Milioni di prodotti ti aspettano. Paga in 3 o 4 rate con Scalapay, direttamente al checkout 🤩". · said · same URL
- The second person is singular and informal ("tu") on the whole page. · observed · same URL
- Reviews shown on the page: "Semplicemente fantastico! Se non ci fosse bisognerebbe inventarlo! Fare acquisti con Scalapay è semplice e comodo". · reported (shopper review, first name and initial) · same URL
- Merchant teaser at the foot of the home: "Hai un E-commerce?" followed by "Offri ai tuoi clienti un metodo di pagamento che già adorano". · said · same URL

### The words on the merchant page (audience: merchant)
- Held: the headline "Aumenta le vendite: i tuoi clienti pagano a rate, tu incassi subito." and the three result numbers. · said · https://blog.scalapay.com/pagamenti-a-rate-con-scalapay
- Line under the headline: "Offri la possibilità di pagare a rate, senza interessi, online e in negozio." · said · same URL (Playwright heading read)
- Section headers, in order as read: "Semplice, trasparente, senza sorprese.", "Vendi con Scalapay online e in negozio.", "Il pagamento rateale online.", "Il pagamento rateale, anche in cassa.", "Sei modi in cui Scalapay fa crescere il tuo business.", "I brand che vendono con Scalapay raccontano la differenza.", "Inizia a vendere con Scalapay in 3 step.", "Domande frequenti", "Pronto ad aumentare le vendite?". · said · same URL
- Pricing sentence: "Paghi solo sulle transazioni elaborate. Nessun costo nascosto, nessun vincolo, nessun canone." · said · same URL (Exa search highlight)
- Risk sentence: "Scalapay si assume ogni rischio in caso di mancato pagamento. Tu incassi subito e non ci pensi più." · said · same URL
- FAQ tone, the question wording: "Quando vengo pagato?" and "Posso vendere qualsiasi prodotto?" and "Per quanto tempo sono vincolato?", answered in short sentences, for example "Entro 5 giorni lavorativi dal completamento dell'acquisto." · said · same URL
- The second person is singular and informal ("tu", "tuoi") on the merchant page too, the same register as the consumer home. · observed · same URL
- The stores page, same register: "Offri ai tuoi clienti la possibilità di acquistare oggi e pagare in 3 o 4 rate, senza interessi." · said · https://blog.scalapay.com/offri-i-pagamenti-a-rate (Exa search highlight)

### The words in the press room and the blog (audience: merchant, trade press, partners)
- A press release is third person with a dateline (Milano, 27 luglio 2026) and one quoted founder line. First sentence: "Scalapay sta ampliando la partnership con Stripe per rendere ancora più semplice l'accesso ai propri servizi Buy Now, Pay Later da parte delle aziende internazionali." · said · https://blog.scalapay.com/blog/il-buy-now-pay-later-di-scalapay-%C3%A8-ora-ancora-pi%C3%B9-accessibile-alle-aziende-che-utilizzano-stripe-in-oltre-30-paesi (Exa search highlight)
- The CEO line in that release: "«Con Stripe condividiamo l'obiettivo di rendere i pagamenti sempre più semplici per merchant e consumatori», afferma Simone Mancini, CEO di Scalapay." · said · same URL
- A guide opens with the reader's problem as a question: "Fai fatica ad incrementare i nuovi clienti del tuo e-commerce in un mercato extra competitivo come quello attuale?" · said · https://blog.scalapay.com/blog/boosting-customer-acquisition-through-popular-payment-methods (Exa search highlight, article dated 2024-04-10)
- A myths article states each claim and answers it in one word: "Mito 1: Il BNPL è solo per i giovani e chi ha difficoltà economiche? Falso." · said · https://blog.scalapay.com/blog/bnpl-6-miti-da-sfatare-per-accelerare-il-successo-del-tuo-e-commerce (dated 2024-11-27)
- A case study opens with a sector claim and then a section called "La sfida" and one called "I risultati": "Nel settore dell'arredamento online, il momento del checkout rappresenta spesso uno dei principali ostacoli alla conversione." · said · https://blog.scalapay.com/testimonials/come-mobili-fiver-ha-moltiplicato-gli-acquisti-e-ridotto-i-costi-di-marketing-con-scalapay (dated 2026-07-20)
- Case studies carry the merchant's own quote at the end, for example "Il BNPL non è più un nice-to-have, ma un elemento centrale della nostra proposta di valore." (Mobili Fiver, Ecommerce Director) · reported (merchant's words, published by Scalapay) · same URL
- Three merchant quotes in three case studies share the phrase "si è rivelato": "Scalapay si è rivelato una leva strategica fondamentale per il nostro business." (Mobili Fiver), "Scalapay si è rivelato uno strumento chiave sia per l'acquisizione che per la retention dei nostri clienti." (Kasanova), "Scalapay si è rivelato un acceleratore strategico per Stroili, contribuendo ad aumentare lo scontrino medio retail e il tasso di conversione di 2,5 volte, potenziando le vendite di fascia premium tra Gen Z e Millennial e favorendo l'acquisizione di nuovi clienti." (Stroili). · reported · https://blog.scalapay.com/testimonials/come-mobili-fiver-ha-moltiplicato-gli-acquisti-e-ridotto-i-costi-di-marketing-con-scalapay ; https://blog.scalapay.com/testimonials/come-kasanova-ha-accelerato-acquisizione-e-fidelizzazione-con-scalapay ; https://blog.scalapay.com/testimonials/come-stroili-ha-raggiunto-150-di-conversioni-insieme-a-scalapay

## 02-wiki/01-product-marketing/01-context/01-messaging/taglines.md

- Held, brand concept: "Take your time to enjoy, take your time to pay", and the consumer motto in the narrative file. · said · https://universe.scalapay.com/brand/narrative/
- The public phrase is written two ways: "If you love it, scalapay it" with a lower-case verb on the home page and on the LinkedIn announcement of 2022 ("If you love it, scalapay it ❤️"), and "If you love it, Scalapay it" with a capital in the narrative page. · observed · https://www.scalapay.com/it ; https://www.linkedin.com/posts/johnnymitrevski_thankyou-winningteam-scalapay-activity-6903135893062873088-Hell ; https://universe.scalapay.com/brand/narrative/
- Home headline, consumer: "Quello che ami in 4 rate, senza interessi", the line above it "If you love it, scalapay it", the line under it "Cerca i brand che ami". · said · https://www.scalapay.com/it
- Home page title tag: "Scalapay: Pagamenti semplici e rateali per le cose che ami". · said · https://www.scalapay.com/it (Firecrawl metadata)
- Merchant page headline, Italian: "Aumenta le vendite: i tuoi clienti pagano a rate, tu incassi subito." with the line under it "Offri la possibilità di pagare a rate, senza interessi, online e in negozio." · said · https://blog.scalapay.com/pagamenti-a-rate-con-scalapay
- Merchant page title tag, two parts as returned: "Vendi con Scalapay" and "Aumenta le vendite con il pagamento a rate". · said · https://blog.scalapay.com/pagamenti-a-rate-con-scalapay (Firecrawl metadata)
- Held, English merchant headline: "Boost your revenue with instalment payments". · said · https://blog.scalapay.com/en/partners/simpler
- Held, stores page headline: "I pagamenti a rate per i negozi. Attiva Scalapay e finalmente i tuoi clienti potranno pagare a rate." · said · https://blog.scalapay.com/scalapay-per-negozi-fisici
- Scalapay IP, the payment institute: "Quello che ami in 4 rate, senza interessi" reused on its B2B home (held). · observed · https://paymentinstitute.scalapay.com/home-b2b

Not found: a single main tagline stated as such by the company, other than the brand concept of the narrative page

## 02-wiki/02-demand-generation/01-context/04-content/pillars.md

### What was published, counted
Window: the company page's posts from 2026-07-29 to 2026-11-13 returned by the search tool (21 posts, the list the tool returned, not a count verified on the page), and the blog items seen in its feed, in its report list and on its case-study pages (26 items, 2025-02-12 to 2026-11-24). Each item is placed in one group by what it is about. Counts are of items seen, and the search tool may have returned fewer than were published.

| Group | Company LinkedIn page | Blog | Total |
|---|---|---|---|
| The problem, what the shopper and the merchant face at checkout and in peak season | 2 | 7 | 9 |
| The offer, what Scalapay gives the merchant and what it delivered | 12 | 13 | 25 |
| The people, who works at and talks for Scalapay | 7 | 6 | 13 |

- The problem, company page (2): the two Black Friday survey posts, 2026-11-12 (Italy) and 2026-11-13 (Spain). · observed · https://www.linkedin.com/posts/scalapay_al-black-friday-le-rate-non-servono-solo-activity-7526675206053150722-2KXc ; https://www.linkedin.com/posts/scalapay_espa%C3%B1a-adelantar-gastar-activity-7526959096936390656-RRzC
- The problem, blog (7): the reports "E-commerce: I trend che devi conoscere nel 2025" (2025-02-12), "State of Shopping 2025" (2025-04-02), "Black Friday 2025" (2025-11-19), "State of Shopping 2026" (2026-07-10), "Black Friday 2026" (2026-11-24), and the guides "Come acquisire più clienti grazie ai pagamenti a rate" (2024-04-10) and "BNPL: 6 miti da sfatare per accelerare il successo del tuo e-commerce" (2024-11-27). · observed · https://blog.scalapay.com/reports ; https://blog.scalapay.com/
- The offer, company page (12): five partner and brand announcements (Stripe milestone 2026-07-29, Fit Express 2026-08-06, AliExpress 2026-09-30, CABAIA 2026-10-08, Tramas+ 2026-10-30), one success case (Aosom España, 2026-09-04), and six event posts (E-Forum Fall 2026-09-29, AI Direct Summit 2026-09-23, E-Commerce Connect Porto 2026-10-01, TTG Travel Experience 2026-10-07, E-Show Madrid 2026-10-08, PI LIVE Europe 2026-10-15). · observed · https://linkedin.com/company/scalapay (Exa search, one URL per post in Sources)
- The offer, blog (13): seven 2026 case studies (Sugar 2026-07-10, Mobili Fiver 2026-07-20, JD Sports 2026-07-21 and again 2026-09-21, Kasanova 2026-07-21, Nuna Lie 2026-07-31, Minimal Gamers 2026-08-04), four 2025 case studies (Coin 2025-07-28, Stroili, Clima Convenienza and FRMODA all dated 2025-06-05), and two press releases (PPRO 2026-03-04, Stripe 2026-07-28). · observed · https://blog.scalapay.com/testimonials/tag/case-studies ; https://blog.scalapay.com/
- The people, company page (7): the seven posts of the series "The Visionary Exchange 2026 by Scalapay" (Adidas 2026-08-11, Trenitalia 2026-08-18, Lonsdale Smith 2026-08-25, Pomellato 2026-09-03, Andreoli 2026-09-08, MSC 2026-09-22, Decathlon 2026-10-02). · observed · https://linkedin.com/company/scalapay (Exa search)
- The people, blog (6): the employee profile series, Francesco Gasca (2026-01-12), Michel Cohen (2026-01-19), Giorgio Fuser (2026-01-26), Romina Zanchetta (2026-02-02), Andrea De Lauso (2026-02-09), Silvia Bellomi (2026-02-16). · observed · https://blog.scalapay.com/blog

### Recurring angles inside each group, three each, as the surfaces show them
- The problem, angle 1, what shoppers do at checkout and in peak season: "Il 39% lo usa per poter spendere di più e approfittare delle offerte a tempo." (Italy Black Friday post) and "abbandona il carrello quando il pagamento a rate non è disponibile al checkout", the sentence that follows the "45%" figure on the State of Shopping 2026 page. · said · https://www.linkedin.com/posts/scalapay_al-black-friday-le-rate-non-servono-solo-activity-7526675206053150722-2KXc ; https://blog.scalapay.com/state-of-shopping-2026
- The problem, angle 2, what a merchant gets wrong about instalments: "Mito 1: Il BNPL è solo per i giovani e chi ha difficoltà economiche? Falso." and "Mito 4: Il BNPL è solo un "nice-to-have" per e-commerce e retailer? Falso". · said · https://blog.scalapay.com/blog/bnpl-6-miti-da-sfatare-per-accelerare-il-successo-del-tuo-e-commerce
- The problem, angle 3, how a merchant acquires new customers: "Una strategia semplice, ma estremamente efficace, per attrarre e fidelizzare nuovi clienti è offrire i metodi di pagamento che gli acquirenti amano e si aspettano al giorno d'oggi." · said · https://blog.scalapay.com/blog/boosting-customer-acquisition-through-popular-payment-methods
- The offer, angle 1, a merchant's result in numbers with the merchant's quote: "+76% di Average Order Value (YoY) rispetto agli acquisti effettuati con Pay in 3 e Pay in 4 nello stesso periodo del 2025, confermando una maggiore propensione dei clienti a scegliere configurazioni di valore superiore." (Minimal Gamers) and "+20% di crescita dell' AOV dopo l'integrazione della soluzione." (Mobili Fiver). · said · https://blog.scalapay.com/testimonials/come-minimal-gamers-ha-aumentato-lo-scontrino-medio-del-76-con-scalapay ; https://blog.scalapay.com/testimonials/come-mobili-fiver-ha-moltiplicato-gli-acquisti-e-ridotto-i-costi-di-marketing-con-scalapay
- The offer, angle 2, a new brand or platform joins: "We're excited to announce our new partnership with AliExpress! ✨" and "Siamo felici di annunciare la nostra nuova partnership con Fit Express Holding srl 💪". · said · https://www.linkedin.com/posts/scalapay_electronics-fashion-home-activity-7510952981329215490-eR9h ; https://it.linkedin.com/posts/scalapay_siamo-felici-di-annunciare-la-nostra-nuova-activity-7491157594976272385--YYW
- The offer, angle 3, where Scalapay meets merchants in person: "Anche quest'anno, dal 14 al 16 ottobre Scalapay sarà presente a Rimini al TTG Travel Experience - ITALIAN EXHIBITION GROUP, Padiglione C5 Stand 134." · said · https://it.linkedin.com/posts/scalapay_ttg2026-scalapay-travel-activity-7513610333144502272-Ebc2
- The people, angle 1, a guest from another company talks about leadership: "Real team culture cannot be built on slogans" (MSC Group) and "I don't believe in talent. I believe in sensitivity." (Pomellato). · said · https://www.linkedin.com/posts/scalapay_thevisionaryexchange2026-scalapay-leadership-activity-7508081042776354817-78VO ; https://www.linkedin.com/posts/scalapay_thevisionaryexchange2026-scalapay-leadership-activity-7501248300134809600-UgwJ
- The people, angle 2, a Scalapay employee tells a career: the blog titles read from the address and the feed, "Silvia Bellomi: numeri, relazioni e il coraggio di raccontarsi" and "Andrea De Lauso: crescere dando tempo alle relazioni", the feed cutting the visible titles with "...". · observed · https://blog.scalapay.com/blog/silvia-bellomi-numeri-relazioni-e-il-coraggio-di-raccontarsi ; https://blog.scalapay.com/blog/andrea-de-lauso-crescere-dando-tempo-alle-relazioni
- The people, angle 3, a founder in the first person: "I never thought I'd be in a position to give €1 million away to someone I have never met…" (CEO, 2023-11-15) and "Scalapay is changing the way Europe pays, we now have over 10 million customers on the platform!" (CTO, 2025-10-22). · said · https://www.linkedin.com/posts/simone-mancini-26957a144_i-never-thought-id-be-in-a-position-to-give-activity-7130459645185249281-eXN3 ; https://www.linkedin.com/posts/johnnymitrevski_scalapay-linkedin-activity-7386639961694986240-Nu1R

### Who publishes, and as what
- The company page writes in the company voice, "we" and "our", in the language of the market it addresses: Italian, Spanish, French, Portuguese and English posts alternate, each by country. No post of the 21 returned is labelled as a reshare. · observed · https://linkedin.com/company/scalapay (Exa search)
- A company-page post names an employee as the face of an event: "Daniele Tessari and Chiara Fariselli will be joining industry leaders to connect with brands, retailers, publishers, and technology providers, exchange insights, and explore the latest trends shaping the industry." and "agenda una reunión con Javier Ischia" and "Marque já uma reunião com a Liliana Santos". · said · https://www.linkedin.com/posts/scalapay_marketing-partnership-brands-activity-7516417064895442944-EMaI ; https://www.linkedin.com/posts/scalapay_ventas-ticket-recurrencia-activity-7510590445010313216-DOVx ; https://www.linkedin.com/posts/scalapay_vendas-frequ%C3%AAncia-carrinho-activity-7511322431286980609-78d5
- Simone Mancini, CEO and co-founder: his feed in the search result is mostly "reposted this" of company posts (2024-10-02, 2024-07-17, 2024-07-02) and "shared this" of his own (2024-05-09, 2024-02-08, 2023-12-23, 2023-11-15, 2023-11-13, 2023-09-19). His own post of 2023-11-15 speaks as himself about a company decision: "In speaking to customers I've heard firsthand many tell the story of how Scalapay has helped them to realise a dream." · said · https://linkedin.com/in/simone-mancini-26957a144 ; https://www.linkedin.com/posts/simone-mancini-26957a144_i-never-thought-id-be-in-a-position-to-give-activity-7130459645185249281-eXN3
- Simone Mancini on stage: the Netcomm Forum 2026 session "Reinventare il credito: ritorno alle radici per innovare il retail", 2026-05-07, 10:30, Main stage, billed "A cura di: Scalapay". · said · https://2026.netcommforum.it/ITA/Event/workshop-1139.aspx
- Johnny Mitrevski, co-founder and CTO: first person, short posts. Hiring: "A rare opportunity to work at a Wollongong based, AI-first technology company that is kicking goals on a global scale with over 13 million customers!" (2026-10-14). Engineering and cost: "One of the best parts of being a CTO is looking back over the year and seeing how we've boosted our platform capabilities and delivered business value while cutting costs." (2024-10-04). Partner and finance news with a thank-you to the team: "What a partnership! We've just signed a 3 billion euro debt facility with BNP Paribas that will allow us to grow alongside our major merchant partners and expand market reach." (2024-10-30). · said · https://www.linkedin.com/posts/johnnymitrevski_a-rare-opportunity-to-work-at-a-wollongong-activity-7516246714312450050-Be-M ; https://www.linkedin.com/posts/johnnymitrevski_one-of-the-best-parts-of-being-a-cto-is-looking-activity-7247849241283301376-2f-0 ; https://www.linkedin.com/posts/johnnymitrevski_bnp-paribas-e-scalapay-accordo-da-3-miliardi-activity-7257523099170922496--QYR
- Johnny Mitrevski also reshares the company page, for example the 2022 unicorn announcement under his own thank-you note to the team, and quotes the CEO in a Stripe post of 2025-03-01. · observed · https://www.linkedin.com/posts/johnnymitrevski_thankyou-winningteam-scalapay-activity-6903135893062873088-Hell ; https://www.linkedin.com/posts/johnnymitrevski_it-has-been-an-amazing-ride-and-pleasure-activity-7301390724359471104-Svax
- Other functions that post on their own: a Sales Lead writes the 2023-11-15 giveaway in Italian in the company voice ("Questa volta noi di Scalapay, insieme a Visa, abbiamo voluto esagerare..."), and an Engineering Manager writes "Super proud of our tech teams to make this possible." · said · https://it.linkedin.com/posts/alessio-cuoci-562129105_scalapay-sogno-budgetmarketing-activity-7130495465283796993-EkjW ; https://www.linkedin.com/posts/justinurbanski_this-is-mega-exciting-yes-scalapay-is-giving-activity-7130521394219532288-h2Sz
- No post by the Head of Product, a finance or a legal role was returned. · observed (absence in the search results) · LinkedIn via Exa search

Not found: the Founder viewpoints as the founders state them, since neither founder's feed returned a post that names what he writes about

## 02-wiki/02-demand-generation/01-context/04-content/subtopics.md

The three angles per group are listed under the pillars page above, with their quotes, because the angles are the evidence for both pages.

Not found: any list of the company's own named content series other than "The Visionary Exchange 2026 by Scalapay" and the blog sections "Vendi con scalapay", "Insights", "Storie di successo" and "Report & Ricerche"

## 02-wiki/02-demand-generation/01-context/04-content/funnel.md

### What each surface asks at the end
- Consumer home: "Scopri di più" (after every promo, written "👉 Scopri di più 👈"), "Scarica l'App", "Scopri tutti i negozi", "Cerca" next to the search field "Cerca i brand che ami", and "Vedi tutti" on each carousel. The top bar offers "Accedi". · observed · https://www.scalapay.com/it
- Consumer home, merchant teaser: "Hai un E-commerce?" ends in "Scopri di più", the same verb as the consumer promos. · observed · same URL
- Merchant page: "Inizia ora" in the top bar and "Inizia a vendere con Scalapay" as the button, with "Pronto ad aumentare le vendite?" as the closing header; the two labels ask for the same action. · observed · https://blog.scalapay.com/pagamenti-a-rate-con-scalapay
- Merchant page, step 1 of 3: "Compila il form, firma il contratto, ricevi le credenziali per il tuo portale venditori per integrare Scalapay." · said · same URL
- Blog list and articles: "Leggi l'articolo", "Mostra altri articoli", "Mostra altri case studies", "Mostra altri report", "Carica altri contenuti". · observed · https://blog.scalapay.com/blog ; https://blog.scalapay.com/
- Reports: the Black Friday report page is headed "Scarica il report Black Friday & Holidays Spending Outlook 2026: budget, regali di Natale e pagamenti a rate dei clienti Scalapay in Italia, Francia e Spagna." · said · https://blog.scalapay.com/report-black-friday-spending-scalapay
- LinkedIn, company page, per post type: reports end on a download ("Scaricalo gratis 👉" Italian, "Descarga nuestro informe" Spanish), the leadership series on a video ("Watch the full series from The Visionary Exchange 2026 by Scalapay 👉" and a short link), events on a meeting ("Passate a trovarci allo stand, vi aspettiamo!", "Ven a conocernos, tomar un buen café y descubrir cómo impulsamos el crecimiento de los comercios con soluciones de pago innovadoras."), partnerships on a welcome ("Welcome on board 🚀", "Bienvenue à bord !", "Benvenuti a bordo!"), the Aosom success case on "Descubre más 👉" and the Stripe news on "Read the full article here". · said · https://www.linkedin.com/posts/scalapay_al-black-friday-le-rate-non-servono-solo-activity-7526675206053150722-2KXc ; https://www.linkedin.com/posts/scalapay_espa%C3%B1a-adelantar-gastar-activity-7526959096936390656-RRzC ; https://www.linkedin.com/posts/scalapay_thevisionaryexchange2026-scalapay-leadership-activity-7511712406209904640-u2-_ ; https://es.linkedin.com/posts/scalapay_conversi%C3%B3n-tickets-clientes-activity-7513912684665294848-BKx_ ; https://www.linkedin.com/posts/scalapay_homewear-home-activity-7521848749057536000-2Nj5
- LinkedIn, founders: the CEO's 2023 post ends on two asks, one for each audience: "So dust off those dreams and head over to https://lnkd.in/d7tCahmi to see terms and conditions and participate." and "Own an e-commerce and want to offer each of your customers the chance to win 1m euro this holiday season?" followed by "Register at https://lnkd.in/d-xRSZ6p or leave a comment below." The CTO's hiring posts end on "If you want to kickstart your career, then checkout some of the great roles we have in our global team". · said · https://www.linkedin.com/posts/simone-mancini-26957a144_i-never-thought-id-be-in-a-position-to-give-activity-7130459645185249281-eXN3 ; https://www.linkedin.com/posts/johnnymitrevski_scalapay-linkedin-activity-7386639961694986240-Nu1R
- Case studies carry no closing form in the text returned by search, and the article ends on the merchant's quote or the results list. · observed (search highlights, tail of article not read) · https://blog.scalapay.com/testimonials/come-nuna-lie-ha-aumentato-il-valore-medio-degli-ordini-con-scalapay-pay-in-4

### What is given away
- Reports, at no charge for the reader on LinkedIn wording: "Scaricalo gratis" for the Black Friday & Holidays Spending Outlook 2026; the page shows what is inside ("Quando si muovono i clienti", "Il ruolo del pagamento a rate", "Italia, Francia e Spagna a confronto") and whether a form gates it was not read. · said · https://blog.scalapay.com/report-black-friday-spending-scalapay
- The State of Shopping 2026 report page: "Basato su dati proprietari Scalapay e un sondaggio su oltre 2.200 consumatori in Italia, Spagna, Francia e Portogallo". · said · https://blog.scalapay.com/state-of-shopping-2026
- A video series of talks by guests, The Visionary Exchange 2026, each post linking "the full series". · said · https://www.linkedin.com/posts/scalapay_thevisionaryexchange2026-scalapay-leadership-activity-7511712406209904640-u2-_
- Banner packs and logos for merchants: five zip files of banners and the logo zips on Universe. · observed · https://universe.scalapay.com/?lang=fr
- A newsletter: held, "Più di 50.000 aziende sono iscritte alla nostra newsletter". · said · https://blog.scalapay.com/blog
- To shoppers, in 2023, a prize draw of one million euro and a daily live quiz with a thousand euro prize: "For the slightly smaller dreams… we’re giving users the ability to participate in a daily live quiz with 1k prizes each day via the Scalapay app." · said · https://www.linkedin.com/posts/simone-mancini-26957a144_i-never-thought-id-be-in-a-position-to-give-activity-7130459645185249281-eXN3

### The rhythm
- Blog, the 2026 people series: six articles on six consecutive Mondays, 2026-01-12, 01-19, 01-26, 02-02, 02-09, 02-16 (weekdays worked out from the dates). · observed · https://blog.scalapay.com/blog
- Blog, the same feed then shows 2026-03-04 (PPRO) and 2026-07-28 (Stripe) with nothing dated between them in the list read. · observed · https://blog.scalapay.com/blog
- Blog, case studies cluster: seven dated between 2026-07-10 and 2026-08-04 and one on 2026-09-21, against four dated in 2025 (three of them on the same day, 2025-06-05). · observed · https://blog.scalapay.com/testimonials/tag/case-studies
- Blog, reports: dated 2025-02-12, 2025-04-02, 2025-11-19, 2026-07-10 and 2026-11-24, the last of them on the day before this fetch, tied to the Black Friday calendar. · observed · https://blog.scalapay.com/reports
- LinkedIn company page: 21 posts in 107 days between 2026-07-29 and 2026-11-13, about 1.4 a week, one language per post. The Visionary Exchange posts fall on 2026-08-11, 08-18, 08-25, 09-03, 09-08, 09-22 and 10-02, mostly Tuesdays, so it reads as a series. · observed · https://linkedin.com/company/scalapay (Exa search)
- Event posts run ahead of the event by one to four weeks: the TTG post of 2026-10-07 for 2026-10-14 to 16, the E-Show post of 2026-10-08 for 2026-11-04 and 05. · observed · https://it.linkedin.com/posts/scalapay_ttg2026-scalapay-travel-activity-7513610333144502272-Ebc2 ; https://es.linkedin.com/posts/scalapay_conversi%C3%B3n-tickets-clientes-activity-7513912684665294848-BKx_
- Founder posts are rare in the results: the CEO's own posts returned run 2023-09-19 to 2024-05-09, the CTO's run 2021-04-16 to 2026-10-14, at about two a year in what the search returned. · observed (search-limited) · LinkedIn via Exa search

Not found: a weekly schedule stated by the company, the days of the week assigned to formats

## Conflicts
- Brand secondary colour: the official palette names "The Grape Gatsby" "#8994f5" as the secondary violet ( https://universe.scalapay.com/wp-content/uploads/2022/08/color_secondary_sp.png ) against the consumer site's stylesheet, where the violet that repeats is "#5666f0" 27 times and "#4552c0" 20 times and "#8994f5" is not in the top 15 ( https://cdn.prod.website-files.com/614b9948e0cc06785c60efe7/css/scalapay-main.shared.a1b0f3ee5.min.css ). The Universe site's own inline styles use "#8994f5" 6 times and "#5666f0" 2 times ( https://universe.scalapay.com/brand/brandelements/?lang=fr ).
- Brand pink: the palette gives "#F7CBCF" and "#FBE8E9"; the site stylesheet repeats "#f7cbcf" 19 times and "#fbe8e9" 11 times, and the page's theme-color and the scraper's secondary button use "#f7cace", one step away. The merchant page's top hex values carry no pink at all, only "#5666f0" ( https://blog.scalapay.com/pagamenti-a-rate-con-scalapay ).
- Typefaces: the official page shows Poppins and Fraunces ( https://universe.scalapay.com/wp-content/uploads/2022/08/fraunces.png ) and the download holds Poppins in Regular, SemiBold and Bold, against the live sites, which render Poppins only, in 400, 500, 600 and 700 on the consumer site and the merchant page ( https://www.scalapay.com/it ). Fraunces is requested by the consumer site's font query and used by no element read. Weight 500 is rendered and is not in the download.
- Declared and unloaded faces: the consumer site's stylesheet declares Degular, GT Alpina Standard, Apercu and Ohno Fatface, none of them in the brand files and none rendered ( https://www.scalapay.com/it ).
- Derived against files: the scraper returned secondary "#EBEBFF" on the home page, which is in the stylesheet 26 times, and secondary "#6D7183" on the merchant page, which is in its styles 4 times; no colour of its output is absent from the files, apart from "#F7CACE" and the input text "#333333", which is not in the top 20 of the home stylesheet. It reported the merchant page's framework as "bootstrap" and the home as "custom"; the files show a Webflow asset host for the home and a HubSpot generator tag for the merchant page.
- The public phrase: "If you love it, scalapay it" ( https://www.scalapay.com/it ) against "If you love it, Scalapay it" ( https://universe.scalapay.com/brand/narrative/ ), the verb lower-case on one and capital on the other.
- The name of the merchant call to action: "Vendi con scalapay" with a lower-case brand in the blog's navigation ( https://blog.scalapay.com/blog ) against "Vendi con Scalapay" in the page title and the home navigation ( https://blog.scalapay.com/pagamenti-a-rate-con-scalapay ).
- Names of the identity page: "Brand Assets" in the English navigation of Universe, "Brand Elements" and "Marketing Toolkit" in the French navigation ( https://universe.scalapay.com/brand/brandelements/?lang=fr ), and the English address of "Brand Elements" answers "404. Nothing here".
- Partner-brand count in the company's own boilerplate: "oltre i 10.000 brand associati" at the 2026 Netcomm sponsor page ( https://2026.netcommforum.it/ITA/Sponsor/scalapay.aspx ), "più di 12.000 brand partners" in the CEO quote of 2026-07-27 ( https://blog.scalapay.com/blog/il-buy-now-pay-later-di-scalapay-%C3%A8-ora-ancora-pi%C3%B9-accessibile-alle-aziende-che-utilizzano-stripe-in-oltre-30-paesi ) and "over 15,000 brands" in the company page About text ( https://linkedin.com/company/scalapay ).
- Register: the consumer and merchant pages speak to "tu", while the press releases and the founder quotes in them are third person and formal ( https://blog.scalapay.com/blog/il-buy-now-pay-later-di-scalapay-%C3%A8-ora-ancora-pi%C3%B9-accessibile-alle-aziende-che-utilizzano-stripe-in-oltre-30-paesi ).

## Outside the checklist
- What repeats word for word: the announcement template "We're excited to announce our new partnership with" opens the Tramas+ and AliExpress posts, its Italian, French and Spanish forms open the Fit Express and CABAIA posts, and the closing "Welcome on board 🚀" ends both English ones. · observed · https://www.linkedin.com/posts/scalapay_homewear-home-activity-7521848749057536000-2Nj5 ; https://www.linkedin.com/posts/scalapay_electronics-fashion-home-activity-7510952981329215490-eR9h · voice pillar, offer
- The merchant numbers "+48%" and "+11%" appear in the merchant page, in the 2024 guides, in the Stripe and Visa press and in the CEO's article, held in [[05-projects/complete-your-brain/01-research/2026-11-25-scalapay-audience.md]]. · observed · https://blog.scalapay.com/blog/bnpl-6-miti-da-sfatare-per-accelerare-il-successo-del-tuo-e-commerce · narrative phase
- Visual habits in the copy: an emoji at the start or end of most lines of the company-page posts and the home promos, hashtags in a block at the foot of LinkedIn posts (for example "#TTG2026 #Scalapay #Travel #Turismo #BNPL"), key words set in bold letters, a rocket emoji on partnership posts. · observed · https://linkedin.com/company/scalapay
- Trade-fair sponsorship: Netcomm Forum 2026, "Platinum Sponsor", with a plenary speech and a merchant workshop with Mobili Fiver ("Al di là del checkout: come Mobili Fiver ha moltiplicato gli acquisti e abbassato i costi usando Scalapay come leva di marketing e retargeting"). · said · https://2026.netcommforum.it/ITA/Sponsor/scalapay.aspx · audience phase
- EconomyUp, the 2023 prize draw reported by the press: "Con l'ampliamento della sua piattaforma a oltre mille brand da cui acquistare e pagare in 4 rate senza interessi, la fintech Scalapay copre ora più del 50% dell'e-commerce italiano." · reported · https://www.economyup.it/fintech/scalapay-premio-milione-euro/ · narrative phase
- The company page About text calls Scalapay "one of Europe's favourite Buy now, Pay later solutions" and the Universe intro says "Nous aidons nos partenaires à créer de meilleures expériences d'achat pour leurs clients": the first addresses the shopper, the second the merchant. · observed · https://linkedin.com/company/scalapay ; https://universe.scalapay.com/brand/brandelements/?lang=fr · identity phase
- Seen and left out of the counts: the company page's own follower figure, a count of reactions on each post, the reaction counts on founder posts. · observed · https://linkedin.com/company/scalapay

## Sources
| URL | Tool | Characters | Rendered |
|---|---|---|---|
| https://universe.scalapay.com/ | Playwright | not measured | yes, redirected to ?lang=fr |
| https://universe.scalapay.com/brand/brandelements/?lang=en | Playwright | not measured | 404 page |
| https://universe.scalapay.com/brand/brandelements/?lang=fr | Playwright | not measured | yes |
| https://universe.scalapay.com/wp-content/uploads/2022/08/Scalapay_core_colors_palette_2.png | curl, read as image | image | yes |
| https://universe.scalapay.com/wp-content/uploads/2022/08/color_secondary_sp.png | curl, read as image | image | yes |
| https://universe.scalapay.com/wp-content/uploads/2022/08/poppins-1.png | curl, read as image | image | yes |
| https://universe.scalapay.com/wp-content/uploads/2022/08/fraunces.png | curl, read as image | image | yes |
| https://universe.scalapay.com/wp-content/uploads/2024/12/Scalapay_Typeface.zip | curl, unzipped | file | yes |
| https://universe.scalapay.com/wp-content/uploads/2022/09/Scalapay_colors_palette-1.zip | curl, unzipped | file | files listed, not parsed |
| https://drive.google.com/file/d/1rCL2lDtgs3dqoSyZCG1bd8nhY7m80Vd4/view | none | 0 | not opened |
| https://www.scalapay.com/it | Playwright, Firecrawl branding | 984,470 of stylesheet, 5,000 of text | yes |
| https://cdn.prod.website-files.com/614b9948e0cc06785c60efe7/css/scalapay-main.shared.a1b0f3ee5.min.css | Playwright fetch | part of 984,470 | yes |
| https://blog.scalapay.com/pagamenti-a-rate-con-scalapay | Playwright, Firecrawl branding, Exa search | not measured | yes |
| https://blog.scalapay.com/blog | Playwright, Exa search | 4,500 of text | yes |
| https://blog.scalapay.com/ | Exa search | highlights | yes |
| https://blog.scalapay.com/offri-i-pagamenti-a-rate | Exa search | highlights | yes |
| https://blog.scalapay.com/reports | Exa search | highlights | yes |
| https://blog.scalapay.com/state-of-shopping-2026 | Exa search | highlights | yes |
| https://blog.scalapay.com/report-black-friday-spending-scalapay | Exa search | highlights | yes |
| https://blog.scalapay.com/testimonials/tag/case-studies | Exa search | highlights | yes |
| https://blog.scalapay.com/testimonials/come-mobili-fiver-ha-moltiplicato-gli-acquisti-e-ridotto-i-costi-di-marketing-con-scalapay | Exa search | highlights | yes |
| https://blog.scalapay.com/testimonials/come-jd-sports-ha-trasformato-il-prezzo-in-una-leva-di-conversione-con-scalapay | Exa search | highlights | yes |
| https://blog.scalapay.com/testimonials/come-scalapay-ha-accelerato-la-conversione-di-jd-sports-in-italia | Exa search | highlights | yes |
| https://blog.scalapay.com/testimonials/come-kasanova-ha-accelerato-acquisizione-e-fidelizzazione-con-scalapay | Exa search | highlights | yes |
| https://blog.scalapay.com/testimonials/come-nuna-lie-ha-aumentato-il-valore-medio-degli-ordini-con-scalapay-pay-in-4 | Exa search | highlights | yes |
| https://blog.scalapay.com/testimonials/come-minimal-gamers-ha-aumentato-lo-scontrino-medio-del-76-con-scalapay | Exa search | highlights | yes |
| https://blog.scalapay.com/testimonials/dallefficienza-in-italia-alla-crescita-in-francia-come-sugar-ha-trasformato-scalapay-in-una-leva-strategica-di-crescita | Exa search | highlights | yes |
| https://blog.scalapay.com/testimonials/come-coin-ha-raddoppiato-lo-scontrino-medio-con-scalapay | Exa search | highlights | yes |
| https://blog.scalapay.com/testimonials/come-stroili-ha-raggiunto-150-di-conversioni-insieme-a-scalapay | Exa search | highlights | yes |
| https://blog.scalapay.com/testimonials/come-clima-convenienza-ha-aumentato-gli-ordini-del-40-con-scalapay-durante-la-peak-season | Exa search | highlights | yes |
| https://blog.scalapay.com/testimonials/20-di-scontrino-medio-come-frmoda-ha-migliorato-le-performance-di-vendita-con-scalapay | Exa search | highlights | yes |
| https://blog.scalapay.com/blog/il-buy-now-pay-later-di-scalapay-%C3%A8-ora-ancora-pi%C3%B9-accessibile-alle-aziende-che-utilizzano-stripe-in-oltre-30-paesi | Exa search | highlights | yes |
| https://blog.scalapay.com/blog/bnpl-6-miti-da-sfatare-per-accelerare-il-successo-del-tuo-e-commerce | Exa search | highlights | yes |
| https://blog.scalapay.com/blog/boosting-customer-acquisition-through-popular-payment-methods | Exa search | highlights | yes |
| https://blog.scalapay.com/blog/silvia-bellomi-numeri-relazioni-e-il-coraggio-di-raccontarsi | Exa search | listing only | slug and date only |
| https://blog.scalapay.com/blog/andrea-de-lauso-crescere-dando-tempo-alle-relazioni | Exa search | listing only | slug and date only |
| https://linkedin.com/company/scalapay | Exa search | highlights | yes |
| https://www.linkedin.com/posts/scalapay_al-black-friday-le-rate-non-servono-solo-activity-7526675206053150722-2KXc | Exa search | post text | yes |
| https://www.linkedin.com/posts/scalapay_espa%C3%B1a-adelantar-gastar-activity-7526959096936390656-RRzC | Exa search | post text | yes |
| https://www.linkedin.com/posts/scalapay_homewear-home-activity-7521848749057536000-2Nj5 | Exa search | post text | yes |
| https://www.linkedin.com/posts/scalapay_electronics-fashion-home-activity-7510952981329215490-eR9h | Exa search | post text | yes |
| https://it.linkedin.com/posts/scalapay_ttg2026-scalapay-travel-activity-7513610333144502272-Ebc2 | Exa search | post text | yes |
| https://www.linkedin.com/posts/scalapay_thevisionaryexchange2026-scalapay-leadership-activity-7511712406209904640-u2-_ | Exa search | post text | yes |
| https://www.linkedin.com/posts/simone-mancini-26957a144_i-never-thought-id-be-in-a-position-to-give-activity-7130459645185249281-eXN3 | Exa search | post text | yes |
| https://linkedin.com/in/simone-mancini-26957a144 | Exa search | highlights | yes |
| https://www.linkedin.com/posts/johnnymitrevski_scalapay-linkedin-activity-7386639961694986240-Nu1R | Exa search | post text | yes |
| https://www.linkedin.com/posts/johnnymitrevski_a-rare-opportunity-to-work-at-a-wollongong-activity-7516246714312450050-Be-M | Exa search | post text | yes |
| https://www.linkedin.com/posts/johnnymitrevski_bnp-paribas-e-scalapay-accordo-da-3-miliardi-activity-7257523099170922496--QYR | Exa search | post text | yes |
| https://www.linkedin.com/posts/johnnymitrevski_thankyou-winningteam-scalapay-activity-6903135893062873088-Hell | Exa search | post text | yes |
| https://2026.netcommforum.it/ITA/Event/workshop-1139.aspx | Exa search | highlights | yes |
| https://2026.netcommforum.it/ITA/Sponsor/scalapay.aspx | Exa search | highlights | yes |
| https://www.economyup.it/fintech/scalapay-premio-milione-euro/ | Exa search | highlights | yes |
| https://it.linkedin.com/posts/alessio-cuoci-562129105_scalapay-sogno-budgetmarketing-activity-7130495465283796993-EkjW | Exa search | post text | yes |
| https://www.linkedin.com/posts/justinurbanski_this-is-mega-exciting-yes-scalapay-is-giving-activity-7130521394219532288-h2Sz | Exa search | post text | yes |
