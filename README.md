# Gliticus Jewelery — Ready-to-configure campaign landing page

A ready-to-configure fictional personalised-jewellery campaign landing page built with semantic HTML5, CSS, vanilla JavaScript and Bootstrap **5.3.3**.

## Open the website
1. Extract the ZIP.
2. Open `index.html` in Chrome/Edge/Firefox.
3. Internet access is needed for Bootstrap 5.3.3, Google Fonts and the remote sample images.

## What's included
- `index.html` — complete page, custom CSS and JavaScript embedded in one file.
- `GTM_SETUP.md` — step-by-step GA4, GTM, event and Consent Mode configuration.
- `WEB_ANALYTICS_REPORT_DRAFT.md` — source-based LifeStories As-Is observations, Gliticus To-Be plan and measurement plan.
- `AI_USAGE_LOG.md` — running prompt/output/critique/revision log; continue it with your own testing evidence.
- `SUBMISSION_CHECKLIST.md` — remaining checks and external account steps.

## Bootstrap use
Bootstrap 5.3.3 is loaded from the official CDN. The page uses its responsive grid, navbar/collapse, buttons, form controls, accordion and modal. Brand buttons use Bootstrap's `--bs-btn-*` component variables. Custom CSS and JavaScript are embedded in `index.html`.

## Jewellery builder
- Bracelet or necklace
- Silver or gold-tone finish
- Size choices for each type
- Up to five charms
- Live visual preview
- Live price calculation
- Review modal, copy summary and reset

Demonstration base prices:
- Silver bracelet: €40
- Gold-tone bracelet: €60
- Silver necklace: €42
- Gold-tone necklace: €62

Selected charms add €6–€9 each, and the estimated total updates immediately. These are fictional demo prices. No cart, order, stock or payment processing exists.

## SEO included
- Unique page title and meta description
- Open Graph and Twitter card tags
- Semantic HTML and heading structure
- Descriptive image alt text
- JSON-LD Organization schema for the fictional brand
- Image loading hints, intrinsic dimensions, lazy loading for below-the-fold category images
- Keyboard focus styling and reduced-motion support

The canonical URL and `og:url` are intentionally not set until the final GitHub Pages URL exists. Add them after publishing.

## Analytics status
The code includes Consent Mode v2 defaults and dataLayer events. It does **not** contain a real GA4 property ID or GTM container ID. Those resources must be created in your Google account. Follow `GTM_SETUP.md`, replace `GTM-XXXXXXX`, configure tags/triggers/variables, test Preview and capture evidence. The GTM ID placeholder must not be published.

## Honest limitations
- The sample jewellery photos are remote Unsplash demo images. Replace them with images you have permission to use before final submission.
- No Lighthouse/Core Web Vitals scores are claimed; run tests and record the actual results.
- GitHub Pages is not published yet; create the repository and publish the site.
- The As-Is analytics tag audit of LifeStories still needs to be performed using View Source / Tag Assistant / DevTools. The report does not guess whether LifeStories uses GA4 or GTM.
- The website is a front-end demonstration, not a live ecommerce store.
