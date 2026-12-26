# Paper-Null Colour Relay Between Phones Using Screen Light and Shot-Noise Photon Counting

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital Media & Entertainment](https://unpatentable.org/innovation/?domain=digital-media-entertainment)
**Subdomain:** [Arts Technologies](https://unpatentable.org/innovation/?domain=digital-media-entertainment&subdomain=arts-technologies)

---

### Why We Invented This Technology
People who buy clothes, paint, make-up, fabric, furniture or art from a phone cannot tell what colour will actually arrive, because the camera, the seller's lighting and editing, the screen and the room each shift it. Well over a billion people shop online, and the harm to each is usually modest: extra time comparing photos and reading reviews, wrong purchases, return trips and wasted shipping. It falls hardest on people who cannot easily afford or return a mistake, and on small makers who absorb the refunds. In a 2023 Coresight poll, 16% of US apparel decision-makers reportedly named colour as a top return reason (a secondary citation, and not a measured share of returns), while 2016 Royal Mail research found that 12% of UK online shoppers had returned something because it looked different from its picture. If nothing changes, this avoidable waste continues, because professional colour charts and calibrated monitors do not reach ordinary sellers or shoppers.

### The Innovation
## Abstract
Shoppers cannot trust colour on a phone because every link between object and eye differs. This invention stops trying to correct those links. The seller's phone screen lights the item and an adjacent sheet of ordinary paper with pure red, green and blue, and the camera records only three item-to-paper ratios. The shopper lays paper on their own screen and adjusts it until the two whites match. Their phone then multiplies that matched white by the three ratios. Paper is the shared reference at both ends, so cameras, lamps and rooms largely cancel. Photon statistics check the measurement. No photograph is exchanged, and the shopper's side reveals nothing.

## Background & Prior Work
Parts of this chain exist. [US 11,640,101](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11640101) subtracts an unlit frame from red-, green- and blue-lit frames to obtain reflectance. [A PLOS ONE study](https://journals.plos.org/plosone/article?id=10.1371%2Fjournal.pone.0230561) lights samples with a phone's white screen but calibrates with a colour card. [US 9,530,362](https://patents.google.com/patent/US9530362B2/en) makes displays look paper-like using a colour sensor and stored reflectance data. [US 6,118,455](https://patents.google.com/patent/US6118455) derives a monitor's target white from paper and ambient-light data.

These approaches characterise a device or report a colour in absolute terms. This concept does neither. It carries a dimensionless ratio, taken in the display's own three light bands, from one phone to another. The second phone uses that ratio directly as a drive multiplier, after a by-eye match to the same kind of paper.

## Competitive Landscape & Strategic Edge
Current options are clip-on colorimeters, printed colour cards, paint-matching apps, automatic display white balance and marketplace photo rules. [US 12,008,636](https://eureka.patsnap.com/patent/US12008636B2) views a physical colour standard through the shopper's camera to reduce returns. Each needs special hardware or a manufactured target, or corrects only one end. The blind spot is the belief that colour must be made absolute before it can be sent. Two people need only the same relative reference, and white paper is already in most homes and shops. The second missed opportunity is that phone screens, treated as the problem, are also similar three-band lamps in both people's hands.

## Core Concept
**Inverted assumptions.** Normally a photo is sent and every device is corrected. Here no photo is sent, the screen is the lamp, and the shopper's eye is the final instrument. The eye judges absolute colour poorly but detects a mismatch between touching patches very well.

**Seller measurement.** The seller places the item beside white office paper folded to four layers, 12–20 cm from the screen, with the phone propped and the boundary centred in the front-camera view. The app sets maximum brightness, requests a wide-gamut (Display P3) surface, locks focus, gain and white balance, and disables tone mapping. It shows black, red, black, green, black, blue, black. Each state lasts 200 ms: 100 ms settling, then two 50 ms exposures. Fifty milliseconds contains whole cycles of 100 Hz and 120 Hz lamp flicker and of 60 Hz and 120 Hz screen refresh. The average of the black frames before and after each colour is subtracted, removing room light and slow drift.

For primary *i*, using the camera channel most sensitive to it:

g·r_i = (item_lit − item_dark) / (paper_lit − paper_dark)

Because the illumination is confined to one band, camera sensitivity largely cancels in the ratio. The factor g represents uneven screen light and lens shading. The seller then **moves the paper to the other side of the item** and repeats, which gives r_i/g. The geometric mean, r_i = √(first × second), cancels g, just as swapping the pans exposes an unequal balance. Glossy items are tilted about 30° so the screen's reflection misses the camera.

**Quantum mechanism 1, photon-energy gating.** Office paper is normally a poor white reference because its optical brighteners absorb ultraviolet and glow blue. They absorb mainly at 340–400 nm (above about 3.1 eV). A phone's blue emission peaks near 450–460 nm (about 2.7 eV). A photon below the absorption threshold cannot excite the dye in ordinary one-photon absorption, however bright the screen. Room-excited glow is present in the black frames too and is subtracted. Under screen light, cheap paper therefore behaves as a nearly non-fluorescent white.

The same physics flags neon items, which turn blue photons into green ones. The app calculates:

Q = (green/blue signal under blue light)_item ÷ (same)_paper

An item with Q above 3 is labelled "glows, cannot be shown". This is a starting threshold for pilot tuning, because strong non-fluorescent yellows also raise Q.

**Quantum mechanism 2, photoelectron counting.** Light is detected in discrete quanta, so raw pixel variance follows Var = K·mean + read noise, where K is camera counts per electron. Frame-pair differences over lit and dark regions yield K without a calibrated source. Dividing by K converts the signal to electrons and gives each ratio's uncertainty. The app averages extra frames until random error is below 0.5%. K also tests integrity: scaling the item's signal by a factor k multiplies its variance-to-mean slope by k, so hidden tone mapping or simple retouching breaks the common line. A slope mismatch above 5% rejects the reading. Without unprocessed sensor data, the tag is marked "noise unchecked".

**Privacy-preserving tag.** Output is a short text string holding three ratios, their uncertainty, the glow flag and the noise-check status, for example `PN1 R.412 G.188 B.137 u.01 F0 N1`. Ratios are rounded to their uncertainty. The tag contains no image, room, face, location or sensor fingerprint, and it travels through any listing or message without a server. The shopper's settings and belongings never leave their phone.

**Shopper display.** The shopper lays folded paper over half the lit screen, where they would use the item. The covered half goes black, and automatic colour shifts are turned off or left steady. A two-axis control (warm–cool, green–magenta) and a brightness slider are adjusted until the visible half matches the paper. This null absorbs room light, screen ageing, steady tint settings and the shopper's own colour vision. With matched linear drives w_i and estimated screen glare g_i (default 2% of paper white), the item patch is:

drive_i = r_i(w_i + g_i) − g_i

Linear drives are converted to pixel values with the display's transfer curve. The app can check that curve by lighting the paper at eight grey levels and reading the front camera. Since r_i normally lies between 0 and 1, the patch never needs more light than the matched white.

**Own-object proof.** Before paying, the shopper measures something they own, preferably pale and matte, using the seller's procedure. They display its tag beside the real object. If it matches, the display chain works for their eyes in that room. If not, they adjust until it does, and the correction carries to the seller's tag. This step is **mandatory in daylight**, where ultraviolet excites the shopper's paper and would push the null towards blue. The app can also compare two tags numerically, converting both with the published Display P3 matrix. This answers "does it match my sofa?" without any judgement by eye. After delivery, remeasuring the item gives an objective colour receipt.

## Physics & Logical Feasibility
A 7 × 15 cm screen at 500 cd/m² delivers roughly 200 lux at 15 cm in white, and less per primary. Estimated front-camera saturation at ISO 50, f/2 and 50 ms is about 700 lux on paper, so room light should stay below roughly 500 lux. Averaging 40,000 pixels makes shot noise negligible for most items. Systematic error dominates.

Three bands cannot recover a full spectrum. The method assumes smooth reflectance and similar primaries across phones. A 5 nm primary shift where reflectance changes 1% per nanometre produces about a 5% band error. The design target is a median difference of about 3 CIEDE2000 units. This is an estimate, not a result. The "quantum sensing" here means photon-threshold selection and shot-noise-calibrated detection. No entanglement or exotic hardware is claimed.

## Implementation Readiness & Key Constraints
Every component is software on existing phones. A small team could plausibly reach public release in 12–18 months:
1. Build a two-phone prototype and compare 100 matte samples with a spectrophotometer.
2. Test paper brands, screen types and phone models.
3. Run shopper trials against real items.
4. Publish the open tag specification and reference code.

An indicative budget is $220,000: engineering $110,000, measurement $30,000, trials $40,000, security and specification $15,000, and contingency $25,000. The main dependency is front-camera access. Raw output varies by model, so the fallback is a locked, linear processed stream. LCD phones have broader primaries and need separate validation. Per-colour flashes repeat at 2.5 Hz, below the common three-per-second photosensitivity limit, but a warning and a slower mode remain necessary.

## Utility & Purpose
An ordinary seller can measure an item in an estimated 20 seconds using a phone and paper. An ordinary shopper completes one match per sitting, then views many tagged items in the light where they will be used. This replaces comparing photos, searching reviews and guessing. Early users include second-hand clothing sellers, small paint and fabric shops, furniture resellers, artists and make-up buyers viewing dried swatches. Numerical comparison also helps people with colour-vision deficiency. The method removes the main causes of colour doubt, but not every residual difference, and the app states its uncertainty instead of promising perfection.

## Potential Applications & Impact
Tags could support colour search, matching across sellers, remote repair and repainting, dye-lot checks, print proofs, museum loan records and prop continuity in film. Researchers could use the paper-swap method for low-cost field colorimetry of soil, food or test strips, after validating it for each use.

As an enabling technology, the tag gives physical colour a portable, image-free format that any app can read. Marketplaces could settle "not as described" disputes by remeasurement. Fewer mistaken purchases should mean less return transport and waste, though the size of that effect is unmeasured. More broadly, it demonstrates a reusable pattern: send a ratio to a commonplace object, then let the recipient restore it against their own copy.

## Market/Adoption Feasibility (If Applicable)
The marginal cost is a sheet of paper, and tags are small enough to paste into existing listings, so adoption can begin without marketplace integration. A seller benefits from the first tag because it answers a question buyers already ask. The shopper app is useful even before sellers join, since it can compare possessions at home. The main barriers are habit, phone-model coverage and the extra shopper step. A saved room setting could provide a starting point but should be rechecked when lighting changes. Marketplaces could later show tags natively and accept remeasurements. Open publication lets phone makers build the method into their camera apps.

## Risk & Counterarguments
Three-band measurement can miss metamerism, where colours match under one light and differ under another. Metallic, pearlescent, translucent, strongly textured and very dark items (ratios below about 0.06) are unreliable and should be flagged. Tinted or yellowed paper biases results, so the app should request fresh white paper. A dishonest seller could measure a different object, and an expert could simulate realistic noise. The integrity check deters casual editing but does not prove identity. Live remeasurement and the delivery receipt are the stronger safeguards. Tags should not be the sole legal evidence without validation. Existing patents on sequential illumination may apply in some countries, so implementers need a freedom-to-operate review.

## Open Questions & Future Research Directions
How much do office papers differ under screen light, and would a brightener-free household white, such as some coffee filters, work better? How closely do primaries match across phone generations, and would a small published table of peak wavelengths reduce error? How accurately can untrained people null white at different ages and light levels? Mixed primaries might provide extra checks on camera linearity, though not new spectral bands. Patterned items need a tag for each region. A further privacy extension could let two people learn only whether their items match within a tolerance, using secure two-party comparison, without revealing either colour.

## Novelty Threshold Justification
**Medium Novelty.** This is a cross-domain synthesis with a distinct central mechanism. The closest measurement art found is [US 11,640,101](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11640101), and sequential illumination with dark-frame subtraction is **not** claimed as new. The closest display-side work found is [Color Pass-Through](https://media.eventhosts.cc/Conferences/ECCV2026/pdfs/7432.pdf), which couples camera and display mathematically. The elements believed new, in combination, are:
- per-primary item-to-paper ratios used directly as drive multipliers on another phone nulled by eye to paper;
- side-swapped paper cancelling uneven screen light;
- sub-threshold screen light making brightened paper a usable reference;
- an owned object proving and correcting the display chain.

Only search excerpts, not full texts, were reviewed.

## References & Prior Art Checks
- [US 9,445,749](https://patentimages.storage.googleapis.com/79/db/91/3717238034959c/US9445749.pdf): smartphone test-strip colorimetry with a known reference area.
- [UCL paper](https://discovery.ucl.ac.uk/10086021/1/CIC_Final.pdf): device-specific calibration and uneven phone illumination.
- From recall: photon-transfer method for camera gain; Thornton's prime-colour wavelengths; Finlayson's spectral sharpening.
- Other sources are linked above.

**Prior art searched:**
1. "smartphone display as sequential red green blue light source front camera measure object color reflectance ratio to white paper reference ambient light subtraction patent". Used: US 11,640,101; US 9,445,749.
2. "online shopping true product color patent consumer adjusts display white to match sheet of white paper under room lighting, render product color relative to paper reference". Used: US 12,008,636; US 6,118,455; US 9,530,362.
3. "phone screen illumination front camera colorimeter reflectance under display primaries, white paper optical brightener not excited, ratios reused as display drive on second device after visual paper white match, e-commerce colour". Used: PLOS ONE study; Color Pass-Through; UCL paper. The search tool reported shortening this query, so the brightener, second-device and e-commerce elements remain largely untested.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/paper-null-colour-relay-between-phones-using-screen-light-and-shot-noise-photon-counting)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-paper-null-colour-relay-between-phones-using-screen-light-and-shot-noise-photon-counting)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-paper-null-colour-relay-between-phones-using-screen-light-and-shot-noise-photon-counting)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Paper-Null-Colour-Relay-Between-Phones-Using-Screen-Light-and-Shot-Noise-Photon-Counting.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Paper-Null-Colour-Relay-Between-Phones-Using-Screen-Light-and-Shot-Noi.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Paper-Null-Colour-Relay-Between-Phones-Using-Screen-Light-and-Shot-N.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/c1687pCedjOiGu0ba2-KExXsMagvnC00wfMV0ZObndE)
- [View Implementation Guide on Arweave](https://arweave.net/iwnzG2aheLKWmlDaN8gDJcaqPrfkLOOsAdS49kV6Ngg)

**Suggested Citation:**
> Unpatentable.org (2026). *Paper-Null Colour Relay Between Phones Using Screen Light and Shot-Noise Photon Counting.* Defensive Publication Series.
> https://unpatentable.org/innovation/paper-null-colour-relay-between-phones-using-screen-light-and-shot-noise-photon-counting

---

```json
{
  "domain": "Digital Media & Entertainment",
  "subdomain": "Arts Technologies",
  "published": "2026-12-26",
  "arweave_main_tx": "c1687pCedjOiGu0ba2-KExXsMagvnC00wfMV0ZObndE",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "iwnzG2aheLKWmlDaN8gDJcaqPrfkLOOsAdS49kV6Ngg",
  "value_unlocked": "$0.3B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
