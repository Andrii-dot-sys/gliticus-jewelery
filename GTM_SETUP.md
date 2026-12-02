# GA4 + Google Tag Manager setup — Gliticus Jewelery

This website is instrumented for Consent Mode v2 and pushes two required custom events to `dataLayer`. **A real GA4 property and GTM container must still be created in the student's Google account.** This project cannot create those account resources or invent their IDs.

## 1. Create the accounts/resources
1. Open Google Analytics and create an account/property named `Gliticus Jewelery Demo`.
2. Create a Web data stream for the final GitHub Pages URL. Copy the Measurement ID (`G-XXXXXXXXXX`).
3. Open Google Tag Manager and create a Web container named `Gliticus Jewelery Demo`. Copy the Container ID (`GTM-XXXXXXX`).

## 2. Connect GTM to the site
1. Open `index.html`.
2. Find `const GTM_ID = "GTM-XXXXXXX";`.
3. Replace the placeholder with your actual GTM Container ID.
4. Save and republish the website.
5. The site sets Consent Mode v2 defaults before GTM is loaded. GTM loads only after the visitor selects **Accept optional**. If the visitor rejects, optional analytics remains off. The footer's **Cookie settings** link lets them reopen the choice.

Do not publish while the ID is still the placeholder.

## 3. Configure the Google tag
In GTM:
1. Create a Google tag.
2. Set its Tag ID to your GA4 Measurement ID (`G-XXXXXXXXXX`).
3. Set the trigger to Initialization – All Pages (or All Pages if required by the lab instructions).
4. In Consent Settings, ensure the tag requires `analytics_storage`.
5. Save, then test in Preview before publishing.

Because this project uses a basic consent-gated loading pattern, GTM is not loaded until consent is accepted. Keep the consent checks enabled in GTM as a second safeguard.

## 4. Configure custom event 1 — `builder_start`
The site pushes this event the first time a visitor interacts with the builder (base, metal, size or charm choice).

Create:
- Trigger type: Custom Event
- Event name: `builder_start`
- Trigger fires on: All Custom Events with this name
- GA4 Event tag name: `builder_start`
- Parameters:
  - `jewellery_type` → `{{DLV - jewellery_type}}`
  - `metal_finish` → `{{DLV - metal_finish}}`

Create Data Layer Variables for both parameter names above (Data Layer Variable Name must match exactly).

## 5. Configure custom event 2 — `design_review`
The site pushes this event when the visitor clicks **Review my design**.

Create:
- Trigger type: Custom Event
- Event name: `design_review`
- GA4 Event tag name: `design_review`
- Parameters:
  - `jewellery_type` → `{{DLV - jewellery_type}}`
  - `metal_finish` → `{{DLV - metal_finish}}`
  - `size_choice` → `{{DLV - size_choice}}`
  - `charm_count` → `{{DLV - charm_count}}`
  - `estimated_value` → `{{DLV - estimated_value}}`

Create Data Layer Variables for each exact key. Do not send names, email addresses, or other personal data.

## 6. Optional third event — `cta_click`
The page also pushes `cta_click` for the two main CTA links. If used, create a Custom Event trigger and GA4 Event tag named `cta_click`, with parameters `cta_location` and `cta_text`.

## 7. Consent Mode v2
The website code sets these defaults before any GTM script:
- `analytics_storage: denied`
- `ad_storage: denied`
- `ad_user_data: denied`
- `ad_personalization: denied`

When the visitor accepts, the site updates `analytics_storage` to `granted` and loads GTM. Advertising storage remains denied. When the visitor rejects, analytics and advertising storage remain denied and GTM is not loaded.

Test both choices in a fresh browser session:
- Reject: no GTM network request; no GA4 events should be sent.
- Accept: GTM loads; `builder_start` and `design_review` should appear in Tag Assistant and GA4 DebugView/Realtime after the relevant actions.

## 8. Evidence to capture for the assignment
- GA4 property and web stream showing Measurement ID.
- GTM workspace showing the Google tag and both custom event tags.
- Tag Assistant Preview showing `builder_start` and `design_review` fired.
- GA4 DebugView or Realtime showing the events after consent.
- Consent rejection test showing GTM not loaded.
- Consent acceptance test showing analytics permitted.
- GTM published container version after successful Preview testing.

## Important
The project ZIP includes the website code and configuration instructions, not a live Google property/container. Those must be created under the student's Google account, then the real IDs inserted and tested. Never install this demo tracking on LifeStories' live site.
