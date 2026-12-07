## 1. Site Architecture Overview (Proposed Pages)

All pages below are **proposed pages** for Glow Studio. The architecture separates **transactional service pages** (built for local booking intent) from a **central educational pillar** and **10 supporting cluster articles** (built for informational and comparison queries), preventing keyword cannibalization while creating clear user pathways toward enquiries.

```text
glowstudio-hyd.example/ [Proposed]
├── / (Homepage — Local Salon Overview & Booking Hub) [Proposed]
├── /services/ (Core Transactional Service Pages)
│   ├── /services/bridal-makeup/ [Proposed]
│   ├── /services/facials/ [Proposed]
│   ├── /services/hair-styling/ [Proposed]
│   └── /services/manicure-pedicure/ [Proposed]
├── /guides/ (Informational Pillar & Cluster Hub)
│   ├── /guides/complete-salon-beauty-prep-guide/  <-- PILLAR PAGE [Proposed]
│   ├── /guides/hd-vs-airbrush-bridal-makeup/ [Proposed]
│   ├── /guides/pre-bridal-skincare-hair-timeline/ [Proposed]
│   ├── /guides/bridal-makeup-trial-checklist/ [Proposed]
│   ├── /guides/cleanup-vs-facial-difference/ [Proposed]
│   ├── /guides/best-facial-for-sensitive-skin/ [Proposed]
│   ├── /guides/sun-tan-recovery-facial-care/ [Proposed]
│   ├── /guides/prep-hair-before-styling-appointment/ [Proposed]
│   ├── /guides/bridal-hairstyling-flowers-extensions/ [Proposed]
│   ├── /guides/spa-pedicure-vs-regular-pedicure/ [Proposed]
│   └── /guides/salon-hygiene-sterilization-checklist/ [Proposed]
└── /contact-booking/ (Verified Address, Hours, FAQs & Enquiry Form) [Proposed]

```

---

## 2. Pillar, Cluster & Service Page Content Matrix

| Page Role & Proposed URL | Page Topic | Primary Keyword Theme | Secondary Keyword Themes | Search Intent & Funnel Stage | Distinct Purpose (Anti-Cannibalization Rule) |
| --- | --- | --- | --- | --- | --- |
| **Pillar Page** *(Proposed)*<br>

<br>`/guides/complete-salon-beauty-prep-guide/` | **The Complete Salon & Event Beauty Preparation Guide** | beauty salon services guide | pre-event salon checklist, choosing facial hair and makeup services | Informational / Commercial<br>

<br>*(Top-to-Mid Funnel)* | Broad educational hub summarizing all 4 service categories and routing readers to deep-dive cluster guides or service pages. |
| **Cluster 01** *(Proposed)*<br>

<br>`/guides/hd-vs-airbrush-bridal-makeup/` | **HD vs. Airbrush Bridal Makeup: Choosing the Right Finish** | HD vs airbrush bridal makeup | waterproof bridal makeup Hyderabad, best bridal makeup finish for humid weather | Commercial Investigation<br>

<br>*(Mid Funnel)* | Compares application techniques, skin-type fit, and wearability; does not target general bridal booking terms. |
| **Cluster 02** *(Proposed)*<br>

<br>`/guides/pre-bridal-skincare-hair-timeline/` | **Pre-Bridal Skincare & Hair Prep Timeline** | pre bridal skincare routine timeline | when to book pre bridal facial, bridal hair prep schedule | Informational<br>

<br>*(Top Funnel)* | Focuses strictly on scheduling cadence (3 months to 3 days before a wedding) across skin, hair, and nails. |
| **Cluster 03** *(Proposed)*<br>

<br>`/guides/bridal-makeup-trial-checklist/` | **What to Expect & Bring to a Bridal Makeup Trial** | bridal makeup trial checklist | questions to ask bridal makeup artist, how to test bridal makeup | Commercial Investigation<br>

<br>*(Mid Funnel)* | Practical consultation prep guide; supports the Bridal Makeup service page without duplicating package pricing. |
| **Cluster 04** *(Proposed)*<br>

<br>`/guides/cleanup-vs-facial-difference/` | **Cleanup vs. Facial: Which Treatment Fits Your Skin?** | cleanup vs facial difference | how often should you get a facial, quick skin refresh vs full facial | Commercial Investigation<br>

<br>*(Mid Funnel)* | Explains step-by-step differences, duration, and maintenance frequency for routine skincare shoppers. |
| **Cluster 05** *(Proposed)*<br>

<br>`/guides/best-facial-for-sensitive-skin/` | **Choosing a Safe Facial for Sensitive or Reactive Skin** | which facial is best for sensitive skin | gentle facials for acne-prone skin, facial patch test guide | Informational<br>

<br>*(Top-to-Mid Funnel)* | Focuses on ingredient sensitivity, patch testing, and barrier-friendly steps rather than general salon menus. |
| **Cluster 06** *(Proposed)*<br>

<br>`/guides/sun-tan-recovery-facial-care/` | **Managing Sun Tan & Dullness: Salon Facials & Aftercare** | facial for sun tan removal | post-facial sun protection tips, brightening facial aftercare | Commercial Investigation<br>

<br>*(Mid Funnel)* | Covers safe exfoliation/hydration options for Hyderabad sun exposure plus post-treatment aftercare rules. |
| **Cluster 07** *(Proposed)*<br>

<br>`/guides/prep-hair-before-styling-appointment/` | **How to Prep Your Hair Before a Salon Styling Appointment** | how to prep hair before styling appointment | should I wash hair before bridal styling, heat styling prep tips | Informational<br>

<br>*(Top Funnel)* | Answers pre-visit washing, conditioning, and detangling questions so styling holds longer. |
| **Cluster 08** *(Proposed)*<br>

<br>`/guides/bridal-hairstyling-flowers-extensions/` | **Bridal & Festive Hairstyling: Fresh Flowers, Buns & Extensions** | bridal hairstyling with flowers and extensions | South Indian bridal hairdo ideas, party hair styling tips | Commercial Investigation<br>

<br>*(Mid Funnel)* | Showcases structural styling choices (traditional *poola jada*, soft waves, updos) and accessory prep. |
| **Cluster 09** *(Proposed)*<br>

<br>`/guides/spa-pedicure-vs-regular-pedicure/` | **Spa Pedicure vs. Regular Pedicure: Steps & Benefits** | spa pedicure vs regular pedicure | how to maintain pedicure at home, difference between classic and spa nail care | Commercial Investigation<br>

<br>*(Mid Funnel)* | Contrasts standard nail grooming against extended exfoliation/massage tiers and home upkeep. |
| **Cluster 10** *(Proposed)*<br>

<br>`/guides/salon-hygiene-sterilization-checklist/` | **Salon Hygiene Checklist: What to Look for Before Booking** | hygienic pedicure salon checklist | salon tool sterilization standards, safe manicure and pedicure practices | Informational / Trust<br>

<br>*(Mid Funnel)* | Educates readers on sanitation standards across tools, linens, and disposables to build brand trust. |
| **Service Page 01** *(Proposed)*<br>

<br>`/services/bridal-makeup/` | **Bridal & Occasion Makeup Services** | bridal makeup in Hyderabad | bridal makeup packages Hyderabad, engagement makeup artist Hyderabad | Transactional<br>

<br>*(Bottom Funnel)* | Dedicated conversion page for bridal/party bookings, trials, inclusions, and enquiry CTAs. |
| **Service Page 02** *(Proposed)*<br>

<br>`/services/facials/` | **Customized Facial & Skincare Treatments** | facial services in Hyderabad | best facial for glowing skin before wedding, hydrating facials Hyderabad | Transactional<br>

<br>*(Bottom Funnel)* | Dedicated conversion page listing confirmed facial options, durations, and appointment booking. |
| **Service Page 03** *(Proposed)*<br>

<br>`/services/hair-styling/` | **Occasion & Everyday Hair Styling** | hair styling salon in Hyderabad | party hair styling for wedding guests, blow dry and hairdo Hyderabad | Transactional<br>

<br>*(Bottom Funnel)* | Dedicated conversion page for haircuts/styling, event hairdos, and slot enquiries. |
| **Service Page 04** *(Proposed)*<br>

<br>`/services/manicure-pedicure/` | **Hygienic Manicure & Pedicure Services** | manicure and pedicure in Hyderabad | hygienic pedicure salon near me, classic and spa mani pedi Hyderabad | Transactional<br>

<br>*(Bottom Funnel)* | Dedicated conversion page detailing nail service tiers, sanitation protocol, and booking. |

---

## 3. Internal Linking & Anchor Text Plan

Each link below connects pages where a reader naturally needs the next step—moving downward from the Pillar to Cluster guides, sideways between complementary pre-event guides, and upward/forward to Transactional Service Pages.

| Source Page (Proposed) | Destination Page (Proposed) | Link Direction | Suggested Descriptive Anchor Text |
| --- | --- | --- | --- |
| **Pillar:** `/guides/complete-salon-beauty-prep-guide/` | **Cluster 01:** `/guides/hd-vs-airbrush-bridal-makeup/` | Pillar → Cluster | *"comparing HD and airbrush bridal makeup finishes"* |
| **Pillar:** `/guides/complete-salon-beauty-prep-guide/` | **Cluster 04:** `/guides/cleanup-vs-facial-difference/` | Pillar → Cluster | *"understanding the difference between a cleanup and a full facial"* |
| **Pillar:** `/guides/complete-salon-beauty-prep-guide/` | **Cluster 07:** `/guides/prep-hair-before-styling-appointment/` | Pillar → Cluster | *"how to prep your hair before a styling appointment"* |
| **Pillar:** `/guides/complete-salon-beauty-prep-guide/` | **Cluster 09:** `/guides/spa-pedicure-vs-regular-pedicure/` | Pillar → Cluster | *"comparing a spa pedicure with a regular pedicure"* |
| **Cluster 01:** `/guides/hd-vs-airbrush-bridal-makeup/` | **Service 01:** `/services/bridal-makeup/` | Cluster → Service | *"explore bridal makeup consultation and trial options in Hyderabad"* |
| **Cluster 01:** `/guides/hd-vs-airbrush-bridal-makeup/` | **Cluster 02:** `/guides/pre-bridal-skincare-hair-timeline/` | Cluster → Cluster | *"follow a safe pre-bridal skincare timeline"* |
| **Cluster 02:** `/guides/pre-bridal-skincare-hair-timeline/` | **Pillar:** `/guides/complete-salon-beauty-prep-guide/` | Cluster → Pillar | *"our complete salon and event beauty preparation guide"* |
| **Cluster 02:** `/guides/pre-bridal-skincare-hair-timeline/` | **Service 02:** `/services/facials/` | Cluster → Service | *"view customized facial services for pre-wedding skin prep"* |
| **Cluster 03:** `/guides/bridal-makeup-trial-checklist/` | **Service 01:** `/services/bridal-makeup/` | Cluster → Service | *"request a bridal makeup trial appointment"* |
| **Cluster 04:** `/guides/cleanup-vs-facial-difference/` | **Service 02:** `/services/facials/` | Cluster → Service | *"browse facial treatments tailored to your skin type"* |
| **Cluster 05:** `/guides/best-facial-for-sensitive-skin/` | **Cluster 06:** `/guides/sun-tan-recovery-facial-care/` | Cluster → Cluster | *"gentle sun-tan recovery and post-facial aftercare tips"* |
| **Cluster 07:** `/guides/prep-hair-before-styling-appointment/` | **Service 03:** `/services/hair-styling/` | Cluster → Service | *"book an occasion or everyday hair styling session"* |
| **Cluster 08:** `/guides/bridal-hairstyling-flowers-extensions/` | **Service 03:** `/services/hair-styling/` | Cluster → Service | *"check bridal and party hair styling availability"* |
| **Cluster 09:** `/guides/spa-pedicure-vs-regular-pedicure/` | **Service 04:** `/services/manicure-pedicure/` | Cluster → Service | *"explore manicure and pedicure packages in Hyderabad"* |
| **Cluster 10:** `/guides/salon-hygiene-sterilization-checklist/` | **Service 04:** `/services/manicure-pedicure/` | Cluster → Service | *"learn about our hygienic manicure and pedicure process"* |
| **All Service Pages** (`/services/*`) | **Contact Hub:** `/contact-booking/` | Service → Action | *"check appointment availability and salon location details"* |

---

## 4. Implementation Guardrails

* **URL & Cannibalization Discipline:** Keep geographic city modifiers (*"in Hyderabad"*) primarily on the **Homepage**, **Core Service Pages (`/services/*`)**, and **Contact/Location Page**. Keep `/guides/*` URLs focused on the educational question so informational posts do not compete against transactional service pages.
* **Verification Before Live Linking:** Do not publish live internal links until the corresponding destination URLs exist and Glow Studio has verified its actual service menu, hygiene protocols, trial rules, and Hyderabad locality details.