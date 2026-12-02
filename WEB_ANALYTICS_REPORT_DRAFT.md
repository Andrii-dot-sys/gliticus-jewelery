# Web Analytics & Landing Page Report — Working Draft
## Gliticus Jewelery campaign demonstration

**Project type:** Fictional campaign landing page inspired by LifeStories.ie  
**Audit date:** 2 December 2026  
**Important:** Gliticus Jewelery is a fictional student demo brand. Prices are illustrative and no checkout, stock, customer reviews or product specifications are represented.

## A. As-Is: external review of LifeStories.ie

The live LifeStories homepage describes the business as Irish-made personalised jewellery built around icons representing people, places and memories. It states that icons are designed and made in Dublin in sterling silver and gold and hallmarked at Dublin Castle. The page highlights examples including a girl, dog, shamrock and angel, and presents bracelets and necklaces as ways to build a personal story.

The navigation currently exposes Home, Lifestory Icons, Contact, My Lifestory, Stockists, Reviews and Blogs. The page also includes search, country/currency selection, an introductory brand section, blog/news content, an email sign-up and policy links.

### Evidence-based observations
- **Strong proposition:** The story-led concept is clear and distinctive: customers select meaningful icons to represent people, places and milestones.
- **Product discovery:** The icon-led range is central to the offer. The campaign landing page can make this journey more explicit with a direct builder CTA and categories such as Family, Pets and Memories.
- **Navigation:** The live site provides multiple destinations, including icons, reviews, stockists and blogs. A focused campaign landing page can simplify the primary path to the personalisation journey.
- **Availability clarity:** The crawled homepage content displayed a featured sterling-silver Claddagh bracelet at €127 and labelled it sold out. A campaign page should make availability and product status unambiguous beside the purchase action.
- **Trust information:** The homepage communicates Irish design/manufacture and hallmarking. These are valuable trust signals, but should only be repeated on the demo if the fictional brand can substantiate them. This project does not claim them for Gliticus.

### Analytics As-Is limitation
This document does not claim that GA4 or GTM are absent or present on LifeStories. A proper As-Is tag audit must be performed externally using View Source / Tag Assistant / DevTools Network, without logging in or changing the client's website. Record the observed GTM ID, GA4 Measurement ID, or state that none was detected only after completing that check.

## B. To-Be: Gliticus Jewelery demo page

The demo translates the story-led personalised jewellery concept into a focused campaign path:
1. Split hero with a clear “Create your own jewellery” CTA.
2. Family, Pets and Memories discovery categories.
3. Inline jewellery builder for bracelet/necklace, silver/gold-tone finish, size and up to five charms.
4. Live preview and illustrative price estimate.
5. Brand-benefit section and FAQ.
6. Final CTA returning visitors to the builder.

The base prices are €40 for a silver bracelet and €42 for a silver necklace. Gold-tone adds €20 (therefore €60 and €62 before charms). These are fictional project values, not LifeStories prices or verified market prices.

## C. Measurement plan

### Primary campaign goal
Encourage visitors to start and complete a personalised jewellery design preview.

### Custom events
| Event | When it fires | Useful parameters | Decision it supports |
|---|---|---|---|
| `builder_start` | First interaction with the builder | `jewellery_type`, `metal_finish` | Which product type/finish attracts initial engagement |
| `design_review` | Visitor clicks Review my design | `jewellery_type`, `metal_finish`, `size_choice`, `charm_count`, `estimated_value` | Whether visitors progress from exploration to reviewing a design |
| `cta_click` (optional) | Hero/final CTA clicked | `cta_location`, `cta_text` | Which CTA placement attracts engagement |

These events are pushed to the browser dataLayer only after the visitor accepts optional analytics. GTM tags and GA4 reporting require the student's own account IDs and configuration.

## D. Privacy approach

The site sets Google Consent Mode v2 defaults to denied before GTM can load. The visitor is offered equally visible Accept and Reject choices. GTM is loaded only after acceptance; rejection leaves optional analytics off. The visitor can reopen Cookie settings from the footer. This is an academic implementation pattern and should be checked against the institution's requirements and current legal guidance before any real commercial deployment.

## E. Outstanding evidence before final submission
- Complete the external LifeStories analytics tag audit.
- Create GA4 property and GTM web container; add the real IDs to `index.html`.
- Configure the Google tag, event triggers, event tags and Data Layer Variables in GTM.
- Test both consent choices and verify event firing in Tag Assistant and GA4 DebugView/Realtime.
- Run Lighthouse / PageSpeed Insights and record actual mobile/desktop scores and Core Web Vitals. Do not invent scores.
- Test the page at 375px, tablet and desktop widths; capture screenshots.
- Publish to GitHub Pages and update canonical URL and `og:url`.
- Add screenshots and actual outcomes to this report.
