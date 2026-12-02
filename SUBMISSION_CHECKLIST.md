# Final submission checklist

## Landing page / Section B
- [x] Semantic HTML5 structure (`header`, `nav`, `main`, `section`, `article`, `footer`)
- [x] Bootstrap 5.3.3 CDN and Bootstrap responsive layout/components
- [x] Single HTML file with custom CSS and JavaScript embedded
- [x] Jewellery builder interactions and demonstration pricing (charms included in €40/€60 base price)
- [x] Clickable collection cards navigate to builder and preselect a related charm
- [ ] Browser test at 375px, tablet and desktop; save screenshots
- [ ] Validate HTML and check browser console
- [ ] Replace remote sample images with appropriately licensed/original images if required

## SEO / Section C
- [x] Title and meta description
- [x] Open Graph and Twitter card metadata
- [x] Semantic headings and image alt text
- [x] JSON-LD Organization structured data (fictional brand)
- [x] Image lazy loading / intrinsic dimensions / resource hints
- [ ] Add canonical URL and `og:url` after GitHub Pages URL is known
- [ ] Run Lighthouse / PageSpeed Insights and record actual results
- [ ] Review mobile usability and accessibility

## GA4 / GTM / Section C
- [x] Consent Mode v2 default-denied code in the page
- [x] Accept / Reject controls with persistent choice and reopenable settings
- [x] `builder_start` and `design_review` dataLayer events
- [x] Optional `cta_click` dataLayer event
- [ ] Create GA4 property and web stream; record Measurement ID
- [ ] Create GTM web container; insert real GTM ID into `index.html`
- [ ] Configure Google tag, event triggers, GA4 event tags and Data Layer Variables
- [ ] Test Reject: GTM does not load / optional analytics does not run
- [ ] Test Accept: GTM loads and custom events fire
- [ ] Capture Tag Assistant and GA4 DebugView/Realtime evidence
- [ ] Publish GTM container

## Web Analytics Report / Section A
- [x] Initial source-based LifeStories business and page review in `WEB_ANALYTICS_REPORT_DRAFT.md`
- [ ] Perform external analytics tag audit of LifeStories using View Source / Tag Assistant / DevTools
- [ ] Add screenshots and measured findings
- [ ] Complete To-Be evidence after GA4/GTM setup

## AI usage transparency / Section D or E (check exact section label in your module brief)
- [x] Running AI log started in `AI_USAGE_LOG.md`
- [ ] Add actual browser test results and screenshots
- [ ] Record one or more AI mistakes/limitations and your corrections
- [ ] Each student writes their own 300–500 word individual reflection

## Hosting
- [ ] Create GitHub repository
- [ ] Upload `index.html` and supporting documentation
- [ ] Enable GitHub Pages
- [ ] Test public URL
- [ ] Update canonical and `og:url` in HTML
