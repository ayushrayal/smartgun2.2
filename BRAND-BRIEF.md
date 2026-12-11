# BRAND BRIEF: The Pain Company, Smart Massage Gun

Built 11 Dec 2026 from: live product page (built-in browser, computed styles + Shopify product JSON), client-assets/pdp.md, client-assets/theme-css-tokens.txt, palette screenshot, Meta Ads account "The Pain Company". No education.md supplied.

---

## 1. Design tokens (from the live theme, not described)

### Fonts (all loaded on the live page)
| Role | Family | Weights | Source |
|---|---|---|---|
| Headings | **Nohemi** | 700 (H1, H2), 600 (sub-heads, nav titles) | `https://cdn.shopify.com/s/files/1/0646/0647/0244/files/Nohemi-Bold.woff2` and `Nohemi-SemiBold.woff2` |
| Body, buttons, prices | **Poppins** | 400, 700 | Shopify font CDN (also on Google Fonts) |
| Theme heading setting (overridden in custom sections) | Bricolage Grotesque | 400 | not used visibly on this PDP |

Live sizes: H1 40px/52px Nohemi 700; section H2 36px; stat display 45px; body 16px/28.8px, letter-spacing 0.6px; buttons 15px Poppins 400, letter-spacing 1px.

### Colours (computed on the live page, counted by usage)
| Token | Hex | Where it is used live |
|---|---|---|
| `--cream` (page bg) | **#FCF6EF** | Body, header, most sections (68 elements) |
| `--forest` (headings) | **#233B31** | H1, product headings; body copy at 75% opacity |
| `--forest-btn` (primary CTA) | **#243E2C** | "Buy Now at ₹2,700" fill, ATC outline + text |
| `--forest-deep` (dark bands) | **#142D1F** | Dark sections (12 elements) |
| `--forest-2` | #1F3D2A / #1D3A2C | Section headings, dark cards |
| `--sage` | **#6B7D60** | Secondary blocks |
| `--mint` (text on dark) | **#C8DED3** | Most-used text colour, on dark green bands |
| `--offwhite` | #F3F2EC | Text on near-black |
| `--ink-warm` | #242420 / #121210 | Contact cards, near-black surfaces |
| `--gold` (stars) | **#D79D2D** | Star ratings |
| `--navy-text` | #001128 at 75% | Theme body text in cart drawer |
| `--whatsapp` | #075E54 | WhatsApp CTA |
| Logo orange | #FF5C22 (theme scheme) | Logo wordmark only |
Screenshot palette matches: #000000, #FCF6EF, #233B31, #142D1F, #6B7D60, #1F3D2A.

### Shape
- Primary CTA radius **16px** (Buy Now), outline ATC **18px**, 47px tall, padding 12px 16px.
- Theme defaults: `--buttons-radius: 6px` (theme, not used by the custom PDP CTAs), product cards 16px (1.6rem), media 8px, badges/pills 40px.
- Shadows effectively off (opacity 0 to 0.05). Flat, warm, editorial.

### Feel
Cream paper + deep forest green + champagne-gold product. Product photography is beige/gold on warm neutrals; studio shots on charcoal. Calm, premium, not "gym bro".

---

## 2. Trust constants (verbatim from pdp.md)
- Rating line: **"4.6/5"** with **"Everyday comfort for 1200+ users"**. Scope as product-page rating; the review count behind 4.6 is NOT on the page (Judge.me widget). Do not write "1200+ reviews".
- Warranty: **"6-month warranty"**, "against manufacturing defects. Physical damage, water damage and normal wear and tear are not covered."
- Shipping: **"Free shipping"**; "In Maharashtra, we deliver in 2-3 days."
- Support: "Our support team replies within one hour on most days." "No bots. Actual humans." WhatsApp +91 79727 53501, hello@paincompany.in, Instagram @thepaincompany.
- No money-back / returns guarantee wording on the PDP. Refund Policy page exists (not read).

## 3. Price and offer (live Shopify data, 11 Dec 2026)
- Product ID 8276528431204, single variant **47351091724388** ("Default Title"), price **₹3,000**, compare-at **₹3,999** (save ₹999). No selling plans.
- **Extra 10% off prepaid** ("Pay ₹2,700 with UPI and save ₹300"). Applied by GoKwik checkout at payment, not a code. Main CTA live: "Buy Now at ₹2,700".
- **Bundle:** 2 guns ₹5,100 (vs ₹6,000, "Save extra 15%"), via the "Smart Automatic Discounts" Shopify app (auto discount on qty 2).
- **Free Compression Socks - Yellow** (₹399 value) shown in the bundle block. Mechanism unclear.
- Checkout stack: GoKwik (KwikCart side cart + checkout), Shiprocket, Judge.me reviews.

## 4. Product facts (verbatim/exact from pdp.md)
- Weight **190 g**. Phone comparison on PDP: Samsung S25 Ultra 218 g, Google Pixel 10 Pro 207 g, iPhone 17 Pro 206 g.
- Noise **40 dB** ("Whisper quiet"). PDP compares: typical massage gun ~75 dB.
- Motor: **Brushless, industrial grade**, "High-torque, built for sustained use. No overheating under load."
- Speed: **up to 2,400 RPM**. Amplitude **6 mm**.
- Smart-Sensing: pressure sensor reads how hard you press and adjusts intensity in real time. "Press harder into a deep knot and the speed increases, glide over a sensitive spot and it eases off. Automatically." "No buttons required."
- Battery: **1.5 to 2 hours** continuous ("Up to 2 Hours", "Roughly 30 sessions per charge").
- Charging: **USB Type-C**, supplied cable, 5W to 15W USB charger.
- Heads: **2 included**, Tapered (deep tissue) + Soft Flat (gentle relaxation).
- Instant on: "No warmup, no calibration, no waiting."
- Positioning lines: "India's most compact power packed massage gun." "Small enough to carry anywhere. Powerful enough to go deep." "For everyone who needs a massage. But never books one." "Shockingly powerful for its size."

## 5. Real reviews to use (verbatim, attributed, all 5★ on PDP)
1. **Dhawal C.** (8 months ago): "The problem with every massage gun I'd bought before was never power, it was that they were too big and too much hassle, so they lived in a cupboard and I'd forget I owned them. This one is genuinely pocketable... quiet enough that I run it during video calls without anyone noticing. It's the first massage gun I've owned that I actually use daily, simply because it's always with me." (source has an em dash after "power"; render as comma)
2. **Rajat M.** (8 months, photo): "Tried it at an event this brand was sponsoring in Mumbai, it relieved my back so much at the event that I went home and ordered it asap"
3. **Marc Hong Staudt** (2 weeks): "was looking for a smaller one I could travel with easily and this one is not only perfect for travel, but works exactly as advertised!!"
4. **Vikram Choudhary** (8 months): "trips pe jaata rehta hu kaam ke liye... ab ye chota wala bag me daal deta hu. hotel me raat ko legs relax kar leta hu. itne chote me itni power genuinely impressive hai."
5. **Nikhil Karthik** (7 months, photo): "size dekhke laga kamzor hoga but use karke pata chala galat tha. mere papa ke liye liya tha but ab to mai khud use kar raha hu daily."
6. **Sharad Gaike** (8 months): "office bag me permanent jagah de di hai isko... lunch break me thoda sa neck aur shoulder kar leta hu. ekdum fresh."
7. **Rahul Bansal** (7 months): "sabse acchi baat iski portability hai. kahi bhi le jao bag me... value for money"
8. **Vineet Wadhwa** (6 months, photo): "Super convenient pretty effective Wish the charge remained longer 5 star"
Honest-objection reviews worth using in FAQ framing: Akash J. ("heavy duty deep tissue chahiye to shayad kam pade kisi ko"), Kartik Shashtri (wants more attachments).

## 6. The winning ad (see client-assets/ads/winning-ad.md)
**One line:** "The Smart Massage Everyone's Switching To": deep-tissue relief for body pain, stiffness and muscle fatigue after long days, in a pocket-sized gun that adjusts pressure on its own, for gym, office and travel; emotion = tired and sore but never books a massage; offer = limited-time price.
- Video IT_H1: ₹3.34L spend, 290 purchases, ROAS 2.65, CTR 2.29%. Offer-led SG image (Dec): CPA ₹679, ROAS 4.55.
- Message-match phrase for the hero: **"The Smart Massage Everyone's Switching To"** + "pocket-sized deep tissue" + "after long days".
- Ad says "Multiple massage heads" (actual: 2) and "Thousands are switching" (page: 1200+ users). The LP uses the page's exact numbers.

## 7. Photography inventory (client-assets/images/)
- Hero candidates: `Mini_Massage_Pocket.jpg` (gun in trouser pocket, 4096²), `fdhdgdh.jpg` / `5_...jpg` (woman holding gun, charcoal studio), `1000x400p.jpg` (flat lay with phone/earbuds, 2000×848).
- Studio action (charcoal): `1_e3ddbf65` (neck), `2_89e3` (arm), `3_f6b9` (lower back), `4_4410` (shoulder).
- Packshots: `Massagers.jpg` (cream bg), `MiniMassageGun1B` (box, green/yellow), `MiniMassageGun2B` ("Ultra portable design", baked text), `MiniMassageGun5b_1` (two heads, baked text), `Size_1.jpg` (with phone/earbuds).
- Lifestyle moments (match "everywhere" persona): `You_ll_want_to_use_everywhere-1.png` (flight), `-2.png` (library/study), `_4_1.jpg` (office meeting), `Section_3.1.jpg` (mother with baby), `MiniMassageGun6.jpg` (home/gym/office/travel grid, baked text).
- UGC (phone shots): `1780627319...` + `r1` (older man on shoulder), `1783195334...`/`r3`, `1783195337...` x3, `r2`.
- Brand: `pain_company_final_logo.png` (orange on black, 600×300). Payment icons: UPI, Paytm, PhonePe, GPay.
- Unrelated: `1_d29beabb` (yellow compression socks, usable for free-gift line).

## 8. Research (customer language, competitors, objections, evidence)

**How customers describe the problem (from the brand's own reviews):** big guns "lived in a cupboard", "bada gun pack karna possible nai", "need a massage but never book one", neck/shoulder after desk work, legs after travel, "size dekhke laga kamzor hoga" (looks too small to be strong).

**Competitive landscape (India):**
- Budget mini/full guns ₹900 to ₹2,000: HealthSense, Lifelong, AGARO, Flexnest, Antara. A ₹999 HealthSense gun is marketed as the lightest at 399 g; Lifelong's mini lists at ₹3,999 MRP and sells around ₹1,239.
- Decathlon mini gun (6 mm, 2 attachments) around ₹3,999.
- Premium: Theragun Mini runs about ₹19,999, with speeds up to 2,400 percussions per minute.
- **Gap TPC owns:** 190 g (lighter than a phone, roughly half the "lightest" budget gun) + pressure-sensing auto intensity + 40 dB, at a fraction of Theragun Mini's price, sold by a D2C brand with human WhatsApp support.

**Strongest objections:**
1. "So small, can it really go deep?" (Nikhil's review; reviewers of mini guns elsewhere say they're too weak for big muscles; 6 mm amplitude vs ~16 mm on full-size guns).
2. "Battery?" (Vineet wishes it lasted longer; Rahul wants a clearer battery indicator).
3. "Why ₹3,000 when Amazon has ₹999 guns?" (Akash J.)
4. "Only 2 heads?" (Kartik)
5. Warranty only 6 months; no stated returns window on PDP.

**What the evidence supports (so we never overclaim):**
- A 2023 systematic review (11 studies) found massage guns can improve flexibility of posterior-chain muscles, but showed no improvement, or even a decrease, in strength, balance and explosive performance.
- The same review describes them as cost-effective for reducing stiffness and improving range of motion after fatigue.
- A 2021 review of 39 studies, summarised in a 2025 PeerJ paper, concluded they increase flexibility and reduce DOMS (post-workout soreness) but do not significantly affect muscle activation or force.
- **Safe claims:** relaxes tight/stiff muscles, eases post-workout soreness, short-term flexibility, feels like a deep massage. **Avoid:** "cures/treats back pain", "improves blood flow / circulation" (present in brand's own graphic `MiniMassageGun5b_1`; weak evidence), "boosts performance", any medical condition.

Sources: PubMed 37754971 / PMC10532323 (Ferreira et al., 2023, J Funct Morphol Kinesiol); PubMed 37020441 (Sams et al., 2023, IJSPT); PeerJ 20304 (Bartik & Pacholek, 2025); producthunter.in best handheld massagers 2026; Flipkart Lifelong LLGM36; Decathlon.in mini massage gun; TechAdvisor Addsfit Mini review; S3 relief report Q2 mini review.

## 9. Compliance
Category: personal massage device (wellness, health-adjacent). Not a supplement, so no FDA statement. Rules for this page:
- Benefit language = relaxation/recovery ("relaxes tight muscles", "eases post-workout soreness"), never treat/cure/prevent/diagnose.
- Recommended footer disclaimer (brand to approve): "The Smart Massage Gun is a personal massage device for relaxation and muscle recovery. It is not intended to diagnose, treat, cure or prevent any disease. If you are pregnant, have a medical condition, an injury, or a pacemaker, consult a doctor before use. Do not use on the head, throat, spine or bones."
- No invented stats. "Thousands are switching" replaced by "1200+ users".

## 10. Needs the client (cannot be settled without them)
1. **Checkout path.** Live site uses GoKwik. A Shopify cart permalink `/cart/47351091724388:1` may skip the GoKwik 10% prepaid offer. Confirm: is the LP's "₹2,700 with UPI" honoured through `/cart/...` links, or do we link into the PDP / GoKwik?
2. **Bundle discount** (2 for ₹5,100) via Smart Automatic Discounts: confirm it auto-applies on a qty-2 permalink.
3. **Free socks**: how is the gift claimed (auto-added, code, bundle only)? Socks variant ID?
4. **Rating scope**: is 4.6/5 the product's Judge.me rating? How many reviews?
5. **40 dB and "typical ~75 dB"**: test source?
6. **Phone weights** (S25 Ultra 218 g, Pixel 10 Pro 207 g, iPhone 17 Pro 206 g): confirm against manufacturer specs before reuse.
7. **Returns / guarantee** wording, if any beyond the 6-month warranty.
8. **Disclaimer** approval (section 9).
9. **Nohemi** web font: licensed for use on a landing page on another domain?
10. **Videos**: none supplied. The winning video (Meta video 968444662862462) would be strong above the fold if exported.
11. Event photos ("See how people feel at our events!") not in the image set.

### Added during the build (Step 5)
12. **Bundle for 3+ guns:** the LP cart prices every pair at ₹5,100 and sends `/cart/47351091724388:N`. Confirm Smart Automatic Discounts applies per pair (3 guns = ₹8,100).
13. **Prepaid 10% on the bundle:** the LP shows ₹4,590 with UPI for the 2-pack. Confirm the GoKwik prepaid 10% stacks with the bundle discount.
14. **Customer photos:** the 5 UGC photos are shown as "photos shared by customers in their reviews", not attached to named reviewers. Confirm they are review photos and OK to use.
15. **Excluded asset:** `MiniMassageGun5b_1.jpg` (heads graphic) says "improve blood flow". Left off the page for claim safety. Socks photo unused because the free-socks mechanism is unconfirmed.
16. **Nohemi font** is loaded from the brand's Shopify CDN. On a different domain this depends on CORS and the font licence; fallback is Poppins.

### Added in Version 2.1
17. **Customer photos verified** against the live PDP (alt text "Customer photo from ..."): ugc-1 Vineet Wadhwa, ugc-2 Kartik Shashtri, ugc-3 Nikhil Karthik, ugc-4 Akash J., ugc-5 Rajat M. Hinglish highlights are shown in English and labelled as translated, with the original text in the full-review view.
18. **What's in the box** (from the PDP tab): 1 Smart Massage Gun, 2 heads (Tapered, Soft Flat), 1 USB Type-C cable, 1 user manual.
19. **Unboxing video needed.** The section follows the Calf Massager LP pattern (spec list beside a looping muted video). To switch it on, copy the MP4 to assets/ and set data-video="assets/unboxing.mp4" on #unboxMedia in index.html. Until then it shows the real box photo.
20. **PDP says the soft flat head suits "neck and face"**, so the disclaimer no longer says "do not use on the head"; it now lists throat, spine and bones. Brand to approve the final disclaimer wording.

## Round 5 notes (index.html, 11 Dec 2026)

- **Review ratings corrected.** Earlier versions showed every review as 5 stars. The live PDP data gives 4 stars to Abrar, Nikhil, Rahul, Dhawal and Kartik, and 3 stars to Akash. The review wall now shows all 16 reviews with their real ratings, names, dates, text and photos, unedited (Dhawal's review keeps its own em dash).
- **Trust-badge row moved.** The PDP's badge row above the bundle (Free shipping / 6-month warranty / Extra 10% off prepaid) is replaced by the three benefit cards below the buttons, as requested in section 13.
- **Delivery wording, needs the client (21).** The PDP's rotator says Maharashtra 2-3 days, Delhi 4-5, UP and Rajasthan 6-7. The new estimate line is today + 4 to 5 days (Asia/Kolkata), labelled as an estimate. Both appear in the buy box; confirm which promise to keep.
- **Payment logos.** Visa and Mastercard are the store's own footer marks (white originals), recoloured to their official single colours for the light tiles: `assets/pay-visa.webp`, `assets/pay-mastercard.webp`. The older `pay-visa.png` / `pay-mastercard.png` files were corrupt and are no longer used; they can be deleted.
- **Gallery images not used.** `MiniMassageGun2_65b991d2` was not among the harvested assets. `MiniMassageGun5b_1` (heads graphic) stays excluded for its "improve blood flow" claim.
- **Video slots, needs the client (22).** Unboxing: set `data-video="assets/unboxing.mp4"` on `#boxMedia`. Body areas: add `video:"assets/....mp4"` to each entry in `AREAS`.
- **Comparison column** kept as "Booking a massage" (V1 content), per the client's answer.
- V2.1 is saved as `index-v2.1.html`.

## Final polish notes (index.html, 11 Dec 2026, evening)

- **Fonts.** Nohemi Bold (the store's own file) is embedded in index.html, so headings render in Nohemi even when the file is opened locally. Poppins loads from Google Fonts. All Nohemi headings use Bold.
- **Type scale.** Section H2 48 px desktop / 26 px mobile; lead line 17 / 15 px; card titles 20 / 17 px; card descriptions 14 / 13.5 px; chips 14 px. The hero H1 and the final CTA share the display size.
- **Removed:** "Levels as published by The Pain Company." and "Noise figures as published by The Pain Company."
- **What's in the box:** Calf Massager layout (heading and spec rows left, large image right, centred Buy now). Every row comes from the PDP. The video slot is unchanged: set `data-video` on `#boxMedia`.
- **Hero eyebrow:** "The smart massage gun everyone's switching to."
